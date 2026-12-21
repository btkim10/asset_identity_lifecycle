flowchart TD
    A[New Staff Task Created<br><i>Jira Space Name: REDACTED </i>] --> B[Fill Employee Details & Hardware Selection]
    B --> C[Provisioning & Setup Subtasks Generated]
    C --> D[Complete Setup Subtasks]
    D --> E["Manually Transition Parent to 'Onboarded'"]

    E -->|Triggers Jira Automation| F{Automation Engine}

    subgraph Staff Schema ["Staff Schema > Employees"]
        F --> G1["Create / Update Employee Object"]
        G1 --> G2["Set Status = Active"]
        G2 --> G3["Map Department, Role, Phone & Start Date"]
        G3 --> G4["Link Hardware Asset Object(s)"]
    end

    subgraph Asset Registry ["Asset Registry > Hardware Assets"]
        F --> H1["Set Asset Status = Assigned"]
        H1 --> H2["Set 'Assigned to' = Employee Object"]
        H2 --> H3["Link Device to Employee Record"]
    end

    G4 --> I[Sync to Confluence Staff Directory]
    H3 --> J[Device Active & Auditable]



flowchart TD
    A[Offboarding Task Created<br><i>Select Employee & Employment End Date</i>] --> B[Offboarding Subtasks Generated<br><i>Hardware Return & Account Revocation</i>]
    B --> C[Complete Collection & Deactivation Subtasks]
    C --> D["Manually Transition Parent to 'Offboarded'"]

    D -->|Triggers Jira Automation| E{Automation Engine}

    subgraph Staff Schema ["Staff Schema > Employees"]
        E --> F1["Set Status = Inactive"]
        F1 --> F2["Set End Date = Employment End Date"]
        F2 --> F3["Remove from Active Confluence Lists"]
    end

    subgraph Asset Registry ["Asset Registry > Hardware Assets"]
        E --> G1["Set Asset Status = Unassigned"]
        G1 --> G2["Clear 'Assigned to' Attribute"]
        G2 --> G3["Append Former Employee & Date to 'Assignment History'"]
    end

    G3 --> H[Return Device to Spare / Maintenance Pool]