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
| `lifecycle.proto` | `Init` and `Status`: set up and upgrade a service's storage per tenant |
| `schema.proto` | `Describe`: entities, field capabilities, extensions, revertibility |
| `query.proto` | `Get` by IDs, `ResolveIDs` for extension filters |
| `mutation.proto` | `Mutate`, `After`, `Complete`, `Revert` |
| `service.proto` | the five services, call metadata, error codes |

Reading reuses `filtrify.paginate.v1.QueryRequest` and `filtrify.ast.v1.Expr`
unchanged. The example types are in `proto/test/contract/v1/example.proto`.

## The example

Service `crm` owns `Organisation` and `Contact`. Service `hr` owns `Employee`
and adds to the entities of `crm`:

- extension `employee` on `Contact`: employee number and department, as
  output fields, as filter fields and as input of create and update. Setting
  them makes the contact an employee; a duplicate employee number is vetoed.
- extension `headcount` on `Organisation`: the number of employees, as an
  output field and a filter field.

```text
crm  Describe ->
  entities: [
    { name: "Organisation", message_type: "test.contract.v1.Organisation", id_field: "id",
      fields: [{ field: "name", operators: ["=", "contains"], sortable: true },
               { field: "country", operators: ["=", "in"] }],
      create: { supported: true, input_type: "test.contract.v1.CreateOrganisationInput",
                revertibility: REVERTIBILITY_PREPARE },
      update: { ... }, delete: { ... } },
    { name: "Contact", message_type: "test.contract.v1.Contact", id_field: "id",
      fields: [{ field: "organisation_id", operators: ["=", "in"] },
               { field: "email", operators: ["=", "in", "contains"] },
               { field: "last_name", operators: ["=", "contains"], sortable: true }],
      create: { supported: true, input_type: "test.contract.v1.CreateContactInput",
                revertibility: REVERTIBILITY_PREPARE },
      update: { ... }, delete: { ... } }]

hr   Describe ->
  entities: [
    { name: "Employee", message_type: "test.contract.v1.Employee", ... }]
  extensions: [
    { name: "employee", target_entity: "Contact",
      output_type: "test.contract.v1.ContactEmployee",
      filter_fields: [{ field: "employee_number", operators: ["=", "in"] },
                      { field: "department", operators: ["=", "in"] }],
      inputs: [{ operation: OPERATION_CREATE, input_type: "test.contract.v1.ContactEmployeeInput",
                 can_veto: true, revertibility: REVERTIBILITY_COMPENSATE },
               { operation: OPERATION_UPDATE, input_type: "test.contract.v1.ContactEmployeeInput",
                 can_veto: true, revertibility: REVERTIBILITY_COMPENSATE },
               { operation: OPERATION_DELETE, revertibility: REVERTIBILITY_COMPENSATE }] },
    { name: "headcount", target_entity: "Organisation",
      output_type: "test.contract.v1.OrganisationHeadcount",
      filter_fields: [{ field: "employee_count", operators: ["=", ">", ">=", "<", "<="] }] }]
```

The GraphQL schema the gateway builds from it (excerpt):

```graphql
type Organisation {
  id: ID!
  name: String
  country: String
  employeeCount: Int            # hr/headcount
  contacts: [Contact!]!
}

type Contact {
  id: ID!
  organisation: Organisation
  email: String
  firstName: String
  lastName: String
  employeeNumber: String        # hr/employee
  department: String            # hr/employee
}

input ContactWhereInput {
  organisationIdEq: ID
  organisationIdIn: [ID]
  emailEq: String
  emailIn: [String]
  emailContains: String
  lastNameEq: String
  lastNameContains: String
  employeeNumberEq: String      # hr/employee
  employeeNumberIn: [String]    # hr/employee
  departmentEq: String          # hr/employee
  departmentIn: [String]        # hr/employee
  and: [ContactWhereInput!]
  or: [ContactWhereInput!]
  not: ContactWhereInput
}

input CreateContactInput {
  organisationId: ID
  email: String
  firstName: String
  lastName: String
  employeeNumber: String        # hr/employee
  department: String            # hr/employee
}
```

How a filtrify field and operator become a GraphQL input field
(`emailContains`, `departmentIn`) is the gateway's naming rule, not part of
the contract. The same goes for relations such as `Contact.organisation`,
which the gateway resolves with `Get` on `organisation_id`.

## Setting up and upgrading a tenant

Every service owns its storage, so every service creates and migrates it
itself, through `LifecycleService`:

```text
new tenant      gateway -> Init on every service (in parallel)  -> Describe -> build schema
after a deploy  gateway -> Status on every service
                  CURRENT          serve
                  OUTDATED/FAILED  Init, then Describe if description_changed
                  NOT_INITIALISED  Init
                  RUNNING          wait; do not serve the tenant from this service yet
                  NEWER            the service decides (rollback); the gateway logs it
```

```text
crm.Init  { run_id: "r-9" }  ->  { step: "0007_contact_add_phone", state: STARTED }
                                 { step: "0007_contact_add_phone", state: APPLIED, message: "12 403 rows" }
                                 { done: true, version: "7", description_changed: true }
```

- **Idempotent.** An Init on a current tenant changes nothing. A failed
  Init resumes at the step that failed.
- **One at a time per tenant.** A second Init while one runs answers
  `ABORTED`.
- **Independent.** A service's Init must not need another service. `hr`
  stores `contact_id` without a foreign key into `crm`'s tables.
- **Nothing destructive by default.** A step that drops or narrows needs
  `allow_destructive`; `dry_run` lists such steps as `STEP_STATE_DESTRUCTIVE`.
- **Not served before it is ready.** Until a tenant's Init has run, every
  other call of that service for the tenant answers `UNAVAILABLE`.

## A query

All contacts of Swiss organisations with more than 50 employees who work in
sales, or whose email is at acme.ch:

```graphql
contacts(
  filter: {
    organisation: { countryEq: "CH", employeeCountGt: 50 }
    or: [{ departmentEq: "Sales" }, { emailContains: "@acme.ch" }]
  }
  orderBy: [{ field: LAST_NAME }]
  first: 20
) {
  edges { node { lastName employeeNumber organisation { name employeeCount } } }
}
```

```text
1. hr.ResolveIDs     { extension: "headcount", target_entity: "Organisation",
                       filter: employee_count > 50, limit: 10000 }
                     -> ids ["o3", "o8", "o21"]
2. crm.Query         { entity: "Organisation", fieldmask: [id],
                       search: country = "CH" and id in ["o3","o8","o21"] }
                     -> ids ["o3", "o21"]
3. hr.ResolveIDs     { extension: "employee", target_entity: "Contact",
                       filter: department = "Sales", limit: 10000 }
                     -> ids ["c4", "c17", "c40"]
4. crm.Query         { entity: "Contact", fieldmask: [id, organisation_id, last_name],
                       search: organisation_id in ["o3","o21"]
                               and (id in ["c4","c17","c40"] or email contains "@acme.ch"),
                       order: [last_name ASC], paging: { first: 20 } }
                     -> page of Contact
5. hr.Get            { entity: "Contact", extension: "employee",
                       ids: <contact ids of the page>, field_mask: [employee_number] }
   crm.Get           { entity: "Organisation", ids: <organisation ids of the page>,
                       field_mask: [name] }
                     -> in parallel
6. hr.Get            { entity: "Organisation", extension: "headcount",
                       ids: <organisation ids>, field_mask: [employee_count] }
```

Steps 1 and 3 do not depend on each other and run in parallel; so do the
calls of step 5 and 6.

Rules the gateway follows:

- It cuts the filter into the largest sub-expressions that each name the
  fields of one service, and sends each to `ResolveIDs`. Inside such a part,
  `and`, `or` and `not` are the extension's to evaluate.
- `or` and `not` across services work, because each part becomes
  `id in [...]`: `department = "Sales" or email contains "@acme.ch"` becomes
  `id in [<hr ids>] or email contains "@acme.ch"`.
- A filter on a relation (`organisation: {...}`) is resolved to the IDs of
  the related entity first and becomes `organisation_id in [...]`.
- If the owner's part is selective, the gateway may query the owner first
  and send its IDs as `restrict_to`.
- Sorting by an extension field is not possible. An ID list filters, but it
  cannot order a page that another service paginates. `filter_fields` are
  never `sortable`, so there is no `orderBy: EMPLOYEE_COUNT`.
- Output fields of all extensions are fetched with one `Get` per service and
  response level.

## A mutation

Create a contact who is also an employee:

```graphql
createContact(input: {
  organisationId: "o3", email: "anna@acme.ch", firstName: "Anna", lastName: "Muster",
  employeeNumber: "E-104", department: "Sales"
})
```

The gateway splits the input by owner and runs the steps in this order:

```text
1. crm.Mutate        { entity: "Contact", operation: CREATE,
                       input: CreateContactInput{ organisation_id, email, first_name, last_name },
                       phase: PHASE_PREPARE, operation_id: "op-1" }
                     -> id "c52", token "t-crm"              (held, invisible)
2. hr.After          { extension: "employee", target_entity: "Contact",
                       operation: CREATE, target_id: "c52",
                       input: ContactEmployeeInput{ employee_number: "E-104", department: "Sales" },
                       target: Contact{...}, phase: PHASE_IMMEDIATE, operation_id: "op-1" }
                     -> Accepted{ token: "t-hr" }            (Employee created)
                     or Veto{ violations: [{ field: "employee_number", code: "DUPLICATE",
                                             message: "E-104 is already assigned" }] }
3a. accepted:        crm.Complete { token: "t-crm", outcome: COMMIT }
3b. veto or error:   crm.Complete { token: "t-crm", outcome: ABORT }
                     hr.Revert    { token: ... } for every After that already accepted
```

With a veto the client gets a field error on `input.employeeNumber` with the
code `DUPLICATE`, and neither the contact nor the employee exists.

`deleteContact(id: "c52")` runs the same way: `crm.Mutate(DELETE)` held,
then `hr.After(DELETE)`, which removes the employee, then `Complete`.

### Ordering rules

1. **The root goes first.** Extensions need its ID (create) and its row.
2. **The root is held when it can be.** If the root offers
   `REVERTIBILITY_PREPARE`, it runs with `PHASE_PREPARE`. A cancel is then an
   abort, and nobody ever saw the contact. That is the case for root owners in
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
- Batch mutations (`addContacts([...])`): one `Mutate` per row with the same
  `operation_id`, or a repeated input?
- A `Validate` call before the root runs, for extensions whose checks need no
  root ID. It would let the gateway refuse bad input without holding anything.
