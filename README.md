### Workflow - Onboarding
When an onboarding task transitions from To Do or In Progress to Onboarded, a JSM automation rule (Assets Automation - Onboarding) executes the following updates across both schemas:

1. **Create Employee Record (Staff schema):** Creates a new Employees object populated with the employee's name, job role, department, email, employment type, start date, mobile number, and mobile number ownership, setting `Status` to `Active`

2. **Update Hardware & Facilities (Asset Registry schema):** If a laptop is specified on the ticket, the rule branches into the Asset Registry schema to update:

Laptops (objectTypeId = 67): Sets `Asset Status` to `Assigned`, links `Assigned to` to the employee, and records the `Atlassian Account ID`.

Lockers (objectTypeId = 217) & Access Cards (objectTypeId = 184): Runs an AQL lookup against the Staff schema to retrieve the newly created employee's object key, then sets status to `In Use` and links `assigned_to` to that employee.

(If no laptop is referenced on the onboarding task, the rule skips the asset updates and writes an entry to the automation audit log.)

```mermaid
flowchart TD
    A["New Staff Task Created<br/><i>Jira Space: REDACTED</i>"] --> B["Fill Employee Details & Hardware Selection"]
    B -->|"Upstream Jira Automation"| C["Provisioning & Setup Subtasks Generated"]
    C --> D["Complete Setup Subtasks"]
    D --> E["Transition Parent to 'Onboarded'"]

    E -->|"Triggers Assets Automation - Onboarding"| F{"JSM Automation Engine"}

    subgraph StaffSchema ["Staff Schema > Employees"]
        F --> G1["Create Employee Object"]
        G1 --> G2["Set Status = Active"]
        G2 --> G3["Map Role, Department, Email,<br/>Employment Type, Start Date & Mobile"]
    end

    subgraph AssetRegistry ["Asset Registry Schema"]
        F --> H1["Laptops: Set Asset Status = Assigned,<br/>Assigned to = Employee & Account ID"]
        H1 --> H2["AQL Lookup: Retrieve New Employee Key"]
        H2 --> H3["Locker & Access Card:<br/>Set assigned_to = Key & status = In Use"]
    end

    G3 --> I["Confluence Staff Contacts<br/>& Assets Registry Updated"]
    H3 --> J["Assets Active & Auditable"]
```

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

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'system-ui, -apple-system, sans-serif',
    'lineColor': '#64748b',
    'edgeLabelBackground': '#ffffff',
    'clusterBkg': '#f8fafc',
    'clusterBorder': '#cbd5e1'
  },
  'flowchart': { 'curve': 'basis', 'nodeSpacing': 40, 'rankSpacing': 50 }
}}%%
flowchart TD
    A["Offboarding Task Created<br/><i>Select Employee &amp; Employment End Date</i>"] -->|"Upstream Jira Automation"| B["Offboarding Subtasks Generated<br/><i>Hardware Return &amp; Account Revocation</i>"]
    B --> C["Complete Collection &amp; Deactivation Subtasks"]
    C --> D["Manually Transition Parent to 'Offboarded'"]

    D -->|"Triggers Assets Automation - Offboarding"| E{"JSM Automation Engine"}

    subgraph StaffSchema ["Staff Schema &gt; Employees"]
        E --> F1["Set Status = Inactive"]
        F1 --> F2["Set End Date = Employment End Date"]
    end

    subgraph AssetRegistry ["Asset Registry Schema"]
        E --> G1["Laptops: Prepend Date &amp; Name to Assignment History,<br/>Clear 'Assigned to' &amp; Set Asset Status = Unassigned"]
        E --> G2["Access Card &amp; Locker:<br/>Clear 'assigned_to' &amp; Set status = Available"]
        E --> G3["Phone:<br/>Clear 'Assigned to' &amp; Set Status = Unassigned"]
    end

    F2 --> I["Removed from Active Confluence Lists"]
    G1 --> H["Return Device to Spare / Maintenance Pool"]
```