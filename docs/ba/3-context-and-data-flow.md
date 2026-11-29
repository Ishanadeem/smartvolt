# 3. Context Diagram and Data Flow

These diagrams are simplified versions of the ones in the FYP report, redrawn so they display directly on GitHub.

## Context diagram
How SmartVolt connects to the people and systems around it.

```mermaid
flowchart LR
    HU([Household user])
    GU([Guest user])
    AD([Administrator])
    MD[(Spanish market data)]
    WD[(Weather data)]
    LLM([Groq LLM service])
    SV{{SmartVolt}}

    HU -- "day, appliances, questions" --> SV
    SV -- "forecast, plan, savings, answers" --> HU
    GU -- "day, questions" --> SV
    SV -- "forecast and advice (not saved)" --> GU
    AD -- "new dataset, retrain request" --> SV
    SV -- "data status, model accuracy" --> AD
    MD -- "hourly prices and load" --> SV
    WD -- "temperature, wind, solar" --> SV
    SV -- "forecast summary + question" --> LLM
    LLM -- "plain-language advice" --> SV
```

## Data flow diagram (level 0)
The main processes inside SmartVolt and the data stores they use.

```mermaid
flowchart TD
    MD[(Market data)] --> P1
    WD[(Weather data)] --> P1
    AD([Administrator]) -- "upload CSV" --> P1

    P1["1. Clean and merge data"] --> D1[("D1 Market history")]
    D1 --> P2["2. Forecast prices<br/>(N-BEATSx + risk band)"]
    P2 --> D2[("D2 Forecasts and run log")]
    D2 --> P3["3. Build money-saving plan<br/>(appliances, EV, battery, green hours)"]
    D2 --> P4["4. AI assistant"]
    P4 <--> LLM([Groq LLM])
    D2 --> P6["6. Accuracy and history"]
    D3[("D3 Model metrics")] --> P6

    HU([Household user]) -- "login" --> P5["5. Accounts and settings"]
    P5 --> D4[("D4 Users and settings")]
    HU -- "pick day" --> P2
    P3 -- "plan and savings" --> HU
    P4 -- "answers" --> HU
    P6 -- "past forecasts, accuracy" --> HU
```

## User journey: getting a money-saving plan

```mermaid
flowchart TD
    A([User opens SmartVolt]) --> B{Has an account?}
    B -- Yes --> C[Log in]
    B -- No --> D[Continue as guest]
    C --> E[Pick a day]
    D --> E
    E --> F[See 24-hour forecast<br/>with risk band]
    F --> G[Choose appliances]
    G --> H[Get cheapest times<br/>and estimated saving]
    H --> I{Question?}
    I -- Yes --> J[Ask the AI assistant]
    I -- No --> K([Follow the plan])
    J --> K
    C -.-> L[Forecast saved to history]
```

---
[← Back to BA docs](README.md)
