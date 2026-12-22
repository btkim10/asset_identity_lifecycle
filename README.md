# Event-Driven Asset & Identity Lifecycle Automation

Automation repositoriy to demonstrate relational asset schema design, Assets Query Language (AQL) quering, and event-driven onboarding/offboarding workflows in **Jira Service Management (JSM) Assets**.

## Problem overview

Managing employee assigned hardware and status across disconnected spreadsheets resulting in duplicate, incomplete and stale records. This project establishes a single source of truth across two relational JSM Assets schemas (`Staff` and `Asset Registry`), using Jira Automation to handle state transitions automatically when onboarding or offboarding tickets are completed.

## Key Capabilities

* **Relational Data Modeling:** Links `Employees` records in the `Staff` schema to `Laptops`, `Access Cards`, `Lockers`, and `Phones` in the `Asset Registry` schema via foreign-key object references.
* **Automated Onboarding Provisioning:** Creates new employee records upon ticket completion and assigns linked hardware and physical access assets in a single event flow.
* **Automated Offboarding Reclamation:** Transitions departing employees to `Inactive`, records employment end dates, clears asset assignments, updates availability statuses, and appends audit history logs.
* **Reusable AQL Library:** Documents exact filter expressions separated from workflow mutation logic for clarity and maintainability.

## Relational Data Model (Schema Relationships)

The two primary schemas with directional object-reference links - Assets and Staff Schema:
[`ERD`](docs/images/JSM_Assets_ERD.svg)

## Automated Onboarding/Offboarding 
