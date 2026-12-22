### Workflow - Onboarding
When an onboarding task transitions from `To Do` or `In Progress` to `Onboarded`, a JSM automation rule (Assets Automation - Onboarding) executes the following updates across both schemas:

1. **Create Employee Record (Staff schema):** Creates a new Employees object populated with the employee's name, job role, department, email, employment type, start date, mobile number, and mobile number ownership, setting `Status` to `Active`

2. **Update Hardware & Facilities (Asset Registry schema):** If a laptop is specified on the ticket, the rule branches into the Asset Registry schema to update:

Laptops (objectTypeId = 67): Sets `Asset Status` to `Assigned`, links `Assigned to` to the employee, and records the `Atlassian Account ID`.

Lockers (objectTypeId = 217) & Access Cards (objectTypeId = 184): Runs an AQL lookup against the Staff schema to retrieve the newly created employee's object key, then sets status to `In Use` and links `assigned_to` to that employee.

(If no laptop is referenced on the onboarding task, the rule skips the asset updates and writes an entry to the automation audit log.)

![onboarding_flow_diagram](../docs/images/onboarding_flow.svg)

### Workflow - Offboarding
When an offboarding task transitions from `To Do` or `In Progress` to `Offboarded`, a JSM automation rule (Assets Automation - Offboarding) checks whether the leaving employee field `(customfield_12234)` is populated and then updates both schemas:

1. **Deactivate Employee Record (Staff schema):**
Queries Key = "{{issue.customfield_12234.key}}", sets `Status` to `Inactive`, and populates End Date from the ticket (customfield_12150).

2. **Reclaim Assigned Assets (Asset Registry schema):** Branches across four object types assigned to that employee key:

Laptops: Reads existing Assignment History, prepends {{today()}} - {{Name}} - , clears Assigned to, and sets Asset Status to Unassigned.

Access Cards (access_card): Clears assigned_to and sets status to Available.

Lockers (Locker): Clears assigned_to and sets status to Available.

Phones (Phone): Clears Assigned to and sets Status to Unassigned.

(If the leaving employee field is empty, the rule skips all asset updates and logs a diagnostic message to the audit log.)

![offboarding_flow_diagram](../docs/images/offboarding_flow.svg)
