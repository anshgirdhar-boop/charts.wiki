```mermaid
flowchart TD
  %% Original Zo Patient Authentication Flow (speech vs actions, corrected)

  A["Incoming Call"]
  A0["Action: Initial lookup to see if number is on file"]
  B0{"Caller ID present?"}
  A --> A0 --> B0

  %% Caller ID present
  B0 -- "Yes" --> B{"Caller ID matches records?"}
  %% Caller ID absent (EARLY in call, before DOB known)
  B0 -- "No" --> D["Zo says: 'What's your preferred phone number?'"]
  D --> D1["Action: Check if preferred number is on file"]
  D1 --> C["Zo says: 'Can I have your date of birth please?'"]

  %% Caller ID matched vs not matched
  B -- "Yes" --> B1["Zo says: 'Looks like we have your number on file!'"]
  B1 --> C["Zo says: 'Can I have your date of birth please?'"]
  B -- "No" --> X{"Zo says: 'Have you made an appointment with our offices before?'"}
  X -- "No" --> J["Action: Treat as new patient"]
  X -- "Yes" --> C

  %% Search step (EHR-specific)
  C --> F["Action: Search EHR<br/>Most EHRs: by DOB<br/>Athena: by phone + DOB"]
  F --> G{"Search results"}

  %% Outcomes: one / none
  G -- "One match" --> H["Action: Authentication Success"]
  G -- "No match" --> G1{"Using Athena EHR?"}
  G1 -- "Yes" --> F2["Zo says: 'Can I have your last name?'"]
  F2 --> F3["Action: Search by DOB + last name (Athena)"]
  F3 --> G2{"Search results"}
  G2 -- "One match" --> H
  G2 -- "Multiple matches" --> K
  G2 -- "No match" --> I{"Already asked for preferred number (later)?"}
  G1 -- "No" --> I{"Already asked for preferred number (later)?"}
  %% LATE preferred-number path: just retry matching, no new questions
  I -- "No" --> D_LATE["Zo says: 'What's your preferred phone number?'"]
  D_LATE --> RTRY["Action: Retry matching with provided number (no additional questions)"]
  RTRY --> G
  I -- "Yes" --> J["Action: Treat as new patient"]

  %% Outcomes: multiple matches
  G -- "Multiple matches" --> K["Zo says: 'Can I have your last name?' (if not already)"]
  K --> L["Action: Try matches (in parallel):<br/>(phone + DOB + last name) OR (DOB + last name)"]
  L --> M{"Still multiple?"}
  M -- "No" --> H
  M -- "Yes" --> N["Zo says: 'And your first name?'"]
  N --> O["Action: Try match: DOB + last name + first name"]
  O --> P{"Still multiple?"}
  P -- "No" --> H
  %% Final behavior: silent selection only (no transfer)
  P -- "Yes" --> Q["Action: Silent select record with most recent appointment"]
```