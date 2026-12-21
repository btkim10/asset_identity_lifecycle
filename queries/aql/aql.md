### Assets Query Language (AQL) Library

This document contains the Assets Query Language (AQL) queries extracted from the Jira Service Management (JSM) lifecycle automation workflows.

(Each entry documents only the AQL filter expression. Trigger conditions and subsequent attribute mutations are documented separately in the workflow rule definitions (`automation/rules/`). Because GitHub Markdown does not natively highlight Atlassian AQL, code blocks are tagged as `sql` for visual readability..)

#### Field & Schema Reference

| Custom Field ID | Field Name | Type | Purpose |
| :--- | :--- | :--- | :--- |
| `customfield_12136` | Full Name | Short text (plain) | Employee full name used for object creation and lookup |
| `customfield_12184` | Device Name LT | Asset Object | Laptop link for onboarding |
| `customfield_12222` | Access ID | Asset Object | Building/office access card |
| `customfield_12223` | Locker ID | Asset Object | Office locker assignment |
| `customfield_12224` | Department | Asset Object | Employee department |
| `customfield_12228` | Job Role | Asset Object | Employee role |
| `customfield_12230` | Employment Type | Select List (single) | Full-time, part-time, contractor, etc. |
| `customfield_12231` | Work Number | Short text | Assigned mobile/work phone number |
| `customfield_12232` | Email | Text / Email | Employee email address |
| `customfield_12142` | Mobile Number Ownership | Select List (single) | Company-owned vs. personal |
| `customfield_12059` | Start Date | Date picker | Employee start date |
| `customfield_12234` | Employee | Asset Object | Target employee record for offboarding |
| `customfield_12150` | Employment End Date | Date picker | Employee termination/end date |

## 1. Onboarding

### `Schema = Staff`

#### 1.1 Lookup Employee Record 

* `Employees` object where Name equals `{{issue.customfield_12136}}` (Full Name).

```sql
objectType = "Employees" AND Name = "{{issue.customfield_12136}}"
```

### `Schema = Asset Registry`

#### 1.2 Locate Target Laptop

* `objectTypeId = 67`

* `Laptop` object where `Key` equals `{{issue.customfield_12184.Key}}` (Device Name LT).

```sql
objectTypeId = 67 AND Key = "{{issue.customfield_12184.Key}}"
```

#### 1.3 Locate Target Locker

* `objectTypeId = 217`
* Locker object where `KEY` equals `{{issue.customfield_12223.Key}}` (Locker ID).

```sql
objectTypeId = 217 AND KEY = "{{issue.customfield_12223.Key}}"
```

#### 1.4 Locate Target Access Card (`objectTypeId = 184`)

* `objectTypeId = 184`
* Access Card object where `KEY` equals `{{issue.customfield_12222.Key}}` (Access ID).

```sql
objectTypeId = 184 AND KEY = "{{issue.customfield_12222.Key}}"
```

---

## 2. Offboarding

### `Schema = Staff`

#### 2.1 Locate Departing Employee Record

* Employee object where `Key` equals `{{issue.customfield_12234.key}}` (Employee).

```sql
Key = "{{issue.customfield_12234.key}}"
```

### `Schema = Asset Registry`

#### 2.2 Find Assigned Laptops

* `Laptops` object(s) where `Assigned to` equals `{{issue.customfield_12234.key}}` (Employee).

```sql
objectType = "Laptops" AND "Assigned to" = "{{issue.customfield_12234.key}}"
```

#### 2.3 Find Assigned Access Card

* `access_card` object(s) where `assigned_to` equals `{{issue.customfield_12234.key}}` (Employee).

```sql
objectType = "access_card" AND "assigned_to" = "{{issue.customfield_12234.key}}"
```

#### 2.4 Find Assigned Locker

* `Locker` object(s) where `assigned_to` equals `{{issue.customfield_12234.key}}` (Employee).

```sql
objectType = "Locker" AND "assigned_to" = "{{issue.customfield_12234.key}}"
```

#### 2.5 Find Assigned Phone

* `Phone` object(s) where `assigned_to` equals `{{issue.customfield_12234.key}}` (Employee).

```sql
objectType = "Phone" AND "assigned_to" = "{{issue.customfield_12234.key}}"
```