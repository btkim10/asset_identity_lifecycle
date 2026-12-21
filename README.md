# Event-Driven Asset & Identity Lifecycle Automation

An architecture and declarative automation repository demonstrating relational asset schema design, Assets Query Language (AQL) querying, and event-driven onboarding/offboarding workflows in **Jira Service Management (JSM) Assets**.

---

## Overview

Managing employee hardware, physical access, and identity status across disconnected spreadsheets leads to orphaned assets and stale records. This project establishes a single source of truth across two relational JSM Assets schemas (`Staff` and `Asset Registry`), using Jira Automation to handle state transitions automatically when onboarding or offboarding tickets are completed.

## Key Capabilities

* **Relational Data Modeling:** Links `Employees` records in the `Staff` schema to `Laptops`, `Access Cards`, `Lockers`, and `Phones` in the `Asset Registry` schema via foreign-key object references.
* **Automated Onboarding Provisioning:** Creates new employee records upon ticket completion and assigns linked hardware and physical access assets in a single event flow.
* **Automated Offboarding Reclamation:** Transitions departing employees to `Inactive`, records employment end dates, clears asset assignments, updates availability statuses, and appends audit history logs.
* **Reusable AQL Library:** Documents exact filter expressions separated from workflow mutation logic for clarity and maintainability.

## Architecture & Tech Stack

* **Platform:** Jira Service Management (JSM) Cloud & JSM Assets
* **Automation Engine:** Jira Automation (JSON rule definitions)
* **Query Language:** Atlassian Assets Query Language (AQL)
* **API Extraction:** JSM Assets REST API & Postman

## Repository Structure

```text
asset-identity-lifecycle-architecture/
├── automation/
│   ├── rules/
│   │   ├── assets_Automation_Onboarding.json    # Sanitized onboarding rule export
│   │   └── assets_Automation_Offboarding.json   # Sanitized offboarding rule export
│   └── WORKFLOWS.md                             # Detailed triggers, conditions, and attribute updates
├── queries/
│   └── AQL_QUERIES.md                           # Standalone AQL filter library & custom field reference
├── schemas/
│   ├── object_types.json                        # Exported object type definitions (structure only)
│   └── attributes.json                          # Exported attribute schemas & reference constraints
└── README.md
```

## Documentation Quick Links

* **Workflow Logic & State Transitions:** See [`automation/WORKFLOWS.md`](automation/WORKFLOWS.md) for step-by-step rule breakdowns, trigger conditions, and branch actions.
* **AQL Query Library:** See [`queries/AQL_QUERIES.md`](queries/AQL_QUERIES.md) for all standalone AQL queries and Jira custom field mappings.

## Data Sanitization Notice

All Atlassian `cloudId`, `workspaceId`, `accountId`, project identifiers, and internal keys in this repository have been redacted or replaced with synthetic placeholders prior to publication. No live employee records, serial numbers, or production credentials are included.