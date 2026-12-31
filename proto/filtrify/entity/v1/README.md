# filtrify.entity.v1 - the entity contract

A contract between one GraphQL gateway and the services behind it. Every
service describes the entities it owns and what it adds to the entities of
other services. The gateway builds one GraphQL schema per tenant from those
descriptions, and routes filters, inputs and mutations to the service that
owns them.

It solves what GraphQL Federation does not: a service can add **filter
fields and input fields** to an entity it does not own, and can **veto** a
mutation of that entity.

| File | Content |
|---|---|
| `schema.proto` | `Describe`: entities, field capabilities, extensions, revertibility |
| `query.proto` | `Get` by IDs, `ResolveIDs` for extension filters |
| `mutation.proto` | `Mutate`, `After`, `Complete`, `Revert` |
| `service.proto` | the four services, call metadata, error codes |

Reading reuses `filtrify.paginate.v1.QueryRequest` and `filtrify.ast.v1.Expr`
unchanged. The example types are in `proto/test/contract/v1/example.proto`.

## The example

Service `eyevip` owns `Guest`. Service `crm` adds a customer number to it:
as an output field, as a filter field and as an input field of create and
update.

```text
eyevip  Describe ->
  entities: [{ name: "Guest", message_type: "test.contract.v1.Guest", id_field: "id",
               fields: [{ field: "email", operators: ["=", "in", "contains"] },
                        { field: "last_name", operators: ["=", "contains"], sortable: true }],
               create: { supported: true, input_type: "test.contract.v1.CreateGuestInput",
                         revertibility: REVERTIBILITY_PREPARE },
               update: { ... }, delete: { ... } }]

crm     Describe ->
  extensions: [{ name: "customer-number", target_entity: "Guest",
                 output_type: "test.contract.v1.GuestCrm",
                 filter_fields: [{ field: "customer_number", operators: ["=", "in"] }],
                 inputs: [{ operation: OPERATION_CREATE, input_type: "test.contract.v1.GuestCrmInput",
                            can_veto: true, revertibility: REVERTIBILITY_COMPENSATE },
                          { operation: OPERATION_UPDATE, ... },
                          { operation: OPERATION_DELETE, revertibility: REVERTIBILITY_COMPENSATE }] }]
```

The GraphQL schema the gateway builds from it:

```graphql
type Guest {
  id: ID!
  email: String
  lastName: String
  customerNumber: String        # crm
}

input GuestWhereInput {
  emailEq: String
  emailIn: [String]
  emailContains: String
  lastNameEq: String
  lastNameContains: String
  customerNumberEq: String      # crm
  customerNumberIn: [String]    # crm
  and: [GuestWhereInput!]
  or: [GuestWhereInput!]
  not: GuestWhereInput
}

input CreateGuestInput {
  email: String
  lastName: String
  customerNumber: String        # crm
}
```

How a filtrify field and operator become a GraphQL input field (`emailIn`,
`customerNumberEq`) is the gateway's naming rule, not part of the contract.

## A query

```graphql
guests(filter: { emailIn: ["a@x.ch"], customerNumberIn: ["C1", "C2"] },
       orderBy: [{ field: LAST_NAME }], first: 20) {
  edges { node { email customerNumber } }
}
```

```text
1. crm.ResolveIDs    { extension: "customer-number", target_entity: "Guest",
                       filter: customer_number in ["C1","C2"], limit: 10000 }
                     -> ids ["g7", "g9"]
2. eyevip.Query      { entity: "Guest", fieldmask: [id, email],
                       search: email in ["a@x.ch"] and id in ["g7","g9"],
                       order: [last_name ASC], paging: { first: 20 } }
                     -> page of Guest
3. crm.Get           { entity: "Guest", extension: "customer-number",
                       ids: <ids of the page>, field_mask: [customer_number] }
                     -> GuestCrm per ID
```

Rules the gateway follows:

- It cuts the filter into the largest sub-expressions that each name the
  fields of one service, and sends each to `ResolveIDs`. Inside such a part,
  `and`, `or` and `not` are the extension's to evaluate.
- `or` and `not` across services work, because each part becomes
  `id in [...]`: `email = x or customerNumber = y` becomes
  `email = x or id in [<crm ids>]`.
- If the owner's part is selective, the gateway may query the owner first
  and send its IDs as `restrict_to`.
- Sorting by an extension field is not possible. An ID list filters, but it
  cannot order a page that another service paginates. `filter_fields` are
  never `sortable`.
- Output fields of all extensions are fetched with one `Get` per service and
  response level.

## A mutation

```graphql
createGuest(input: { email: "a@x.ch", lastName: "Muster", customerNumber: "C1" })
```

The gateway splits the input by owner and runs the steps in this order:

```text
1. eyevip.Mutate     { entity: "Guest", operation: CREATE,
                       input: CreateGuestInput{ email, last_name },
                       phase: PHASE_PREPARE, operation_id: "op-1" }
                     -> id "g12", token "t-root"            (held, invisible)
2. crm.After         { extension: "customer-number", target_entity: "Guest",
                       operation: CREATE, target_id: "g12",
                       input: GuestCrmInput{ customer_number: "C1" },
                       target: Guest{...}, phase: PHASE_IMMEDIATE, operation_id: "op-1" }
                     -> Accepted{ token: "t-crm" }   or   Veto{ violations }
3a. accepted:        eyevip.Complete { token: "t-root", outcome: COMMIT }
3b. veto or error:   eyevip.Complete { token: "t-root", outcome: ABORT }
                     crm.Revert      { token: ... } for every After that already accepted
```

### Ordering rules

1. **The root goes first.** Extensions need its ID (create) and its row.
2. **The root is held when it can be.** If the root offers
   `REVERTIBILITY_PREPARE`, it runs with `PHASE_PREPARE`. A cancel is then an
   abort, and nobody ever saw the guest. That is the case for root owners in
   the gateway's own process, where the hold is simply the open database
   transaction (`@transactional` in grape).
3. **Extensions that can veto run before those that cannot.** An extension
   with `can_veto: false` runs last, so that nothing vetoes after it.
4. **Within one group, extensions run in parallel.**
5. **The commit order is the reverse of the risk.** Complete the root, then
   `Complete` held extensions. If a `Complete` fails after the root
   committed, the gateway `Revert`s what it can and reports an error.

### What the gateway refuses to build

The schema check at `Describe` time, per tenant:

- Two services add a field of the same name to the same entity.
- An extension with `can_veto: true` on a root with `REVERTIBILITY_NONE`. A
  veto could not be honoured.
- More than one extension with `can_veto: true` and `REVERTIBILITY_NONE` on
  the same operation. If one vetoes after the other has run, the other cannot
  be taken back.
- A `filter_fields` entry with `sortable: true`.
- A type named in a description that is missing from its `types`.

## What this contract does not solve

- **Visibility under compensation.** With `REVERTIBILITY_COMPENSATE`, other
  requests can see a change until its revert. Side effects such as mails or
  webhooks must wait until the whole mutation is complete. The owner keeps
  them in an outbox and releases them on `Complete(COMMIT)`, or on the end of
  `operation_id` for immediate changes.
- **A gateway that dies mid-mutation.** Held changes abort themselves at
  `prepared_until`. Committed changes that should have been reverted are not
  reverted. The gateway needs a log of open `operation_id`s and their tokens
  to finish those after a restart.
- **Large ID lists.** `ResolveIDs` refuses with `RESOURCE_EXHAUSTED` above
  `limit`. A filter field that is often used with broad conditions belongs
  in the owner's database as a copy, not behind `ResolveIDs`.
- **Backward paging and optional totals.** `filtrify.paginate.v1.Paging` has
  only `first` and `after`, and `QueryResponse.total` is always computed.
  Both would be additions to filtrify, not to this package.
- **Nested `has(...)` across services.** Resolved from the inside out, one
  `ResolveIDs` per level. Supported by the rules above, but not optimised.

## Open points

- Should `Describe` stream changes (`WatchDescribe`) instead of the gateway
  polling with `known_revision`?
- Batch mutations (`addGuests([...])`): one `Mutate` per row with the same
  `operation_id`, or a repeated input?
- A `Validate` call before the root runs, for extensions whose checks need no
  root ID. It would let the gateway refuse bad input without holding anything.
