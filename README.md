# Event-Driven Asset & Identity Lifecycle Automation

Automation repositoriy to demonstrate relational asset schema design, Assets Query Language (AQL) quering, and event-driven onboarding/offboarding workflows in **Jira Service Management (JSM) Assets**.

## Architecture & Tech Stack

* **Platform:** Jira Service Management (JSM) Cloud & JSM Assets
* **Automation Engine:** Jira Automation (JSON rule definitions)
* **Query Language:** Atlassian Assets Query Language (AQL)
* **API Extraction:** JSM Assets REST API 

## Problem overview

Managing employee assigned hardware and status across disconnected spreadsheets resulting in duplicate, incomplete and stale records. This project establishes a single source of truth across two relational JSM Assets schemas (`Staff` and `Asset Registry`), using Jira Automation to handle state transitions automatically when onboarding or offboarding tickets are completed.

## Key Capabilities

* **Relational Data Modeling:** Links `Employees` records in the `Staff` schema to `Laptops`, `Access Cards`, `Lockers`, and `Phones` in the `Asset Registry` schema via foreign-key object references.
* **Automated Onboarding Provisioning:** Creates new employee records upon ticket completion and assigns linked hardware and physical access assets in a single event flow.
* **Automated Offboarding Reclamation:** Transitions departing employees to `Inactive`, records employment end dates, clears asset assignments, updates availability statuses, and appends audit history logs.
* **Reusable AQL Library:** Documents exact filter expressions separated from workflow mutation logic for clarity and maintainability. 

## Relational Data Model (Schema Relationships)

The two primary schemas with directional object-reference links - Assets and Staff Schema:
![`ERD`](docs/images/JSM_Assets_ERD.svg)

## Automated Onboarding 
![onboarding_flow_diagram](../docs/images/onboarding_flow.svg)

When an onboarding task transitions from `To Do` or `In Progress` to `Onboarded`, a JSM automation rule (Assets Automation - Onboarding) executes the following updates across both schemas:

1. **Create Employee Record (Staff schema):** Creates a new Employees object populated with the employee's name, job role, department, email, employment type, start date, mobile number, and mobile number ownership, setting `Status` to `Active`

2. **Update Hardware & Facilities (Asset Registry schema):** If a laptop is specified on the ticket, the rule branches into the Asset Registry schema to update:

Laptops (objectTypeId = 67): Sets `Asset Status` to `Assigned`, links `Assigned to` to the employee, and records the `Atlassian Account ID`.

Lockers (objectTypeId = 217) & Access Cards (objectTypeId = 184): Runs an AQL lookup against the Staff schema to retrieve the newly created employee's object key, then sets status to `In Use` and links `assigned_to` to that employee.

(If no laptop is referenced on the onboarding task, the rule skips the asset updates and writes an entry to the automation audit log.)

## Automated Offboarding
![offboarding_flow_diagram](../docs/images/offboarding_flow.svg)

When an offboarding task transitions from `To Do` or `In Progress` to `Offboarded`, a JSM automation rule (Assets Automation - Offboarding) checks whether the leaving employee field `(customfield_12234)` is populated and then updates both schemas:

1. **Deactivate Employee Record (Staff schema):**
Queries Key = "{{issue.customfield_12234.key}}", sets `Status` to `Inactive`, and populates End Date from the ticket (customfield_12150).

2. **Reclaim Assigned Assets (Asset Registry schema):** Branches across four object types assigned to that employee key:

Laptops: Reads existing Assignment History, prepends {{today()}} - {{Name}} - , clears Assigned to, and sets Asset Status to Unassigned.

Access Cards (access_card): Clears assigned_to and sets status to Available.

Lockers (Locker): Clears assigned_to and sets status to Available.

Phones (Phone): Clears Assigned to and sets Status to Unassigned.

(If the leaving employee field is empty, the rule skips all asset updates and logs a diagnostic message to the audit log.)

## Reusable AQL Library
 See [`queries/AQL_QUERIES.md`](queries/AQL_QUERIES.md) for all standalone AQL queries and Jira custom field mappings.

 ## Repository Structure

```text
asset-identity-lifecycle-architecture/
├── automation/
│   └── rules/
│       ├── assets_Automation_Onboarding.json    # Sanitized onboarding rule export
│       └── assets_Automation_Offboarding.json   # Sanitized offboarding rule export                      
├── queries/
│   └── AQL_QUERIES.md                           # Standalone AQL filter library & custom field reference
├── schemas/
│   ├── object_types.json                        # Exported object type definitions (structure only)
│   └── attributes.json                          # Exported attribute schemas & reference constraints
└── README.md                                    # Detailed workflows, triggers, conditions, and attribute updates
