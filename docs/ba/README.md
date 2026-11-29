# SmartVolt – Business Analysis Documentation

SmartVolt was built as a **Final Year Project by a team of 3 students** at the University of Management
and Technology, Lahore, using **Agile (Scrum)** over **6 sprints**, with Jira for the backlog,
Figma for UI design and GitHub for code. These pages show the business analysis behind the app.

## Contents

| # | Document | What it shows |
|---|---|---|
| 1 | [Problem, scope and stakeholders](1-scope-and-stakeholders.md) | Problem statement, objectives, in / out of scope, stakeholders, actors, competitor comparison |
| 2 | [Product backlog](2-product-backlog.md) | 15 epics and 56 user stories with priority, acceptance criteria, story points and status |
| 3 | [Context and data flow](3-context-and-data-flow.md) | Context diagram, level-0 data flow diagram, user journey |
| 4 | [Data model](4-data-model.md) | Entity-relationship diagram and data dictionary |
| 5 | [Traceability](5-traceability-matrix.md) | Requirements mapped to screens and test cases, plus model accuracy |

## At a glance

| | |
|---|---|
| User stories | 56 (15 High, 29 Medium, 12 Low priority) |
| Story points | 220 |
| Sprints | 6 |
| UI screens designed | 12 |
| Test cases | 23 |
| Requirements traced to a screen and a test | 56 / 56 |
| Forecast accuracy | MAPE 8.02% (better than naive, ARX and LSTM) |

## My role
I owned and delivered **19 of the 56 user stories** (marked ★ in the [backlog](2-product-backlog.md)), mainly:
- **Data:** cleaning and merging the four-year market and weather dataset, and the admin dataset upload
- **Forecast experience:** the 24-hour forecast, day selection, the forecast chart, hourly table and risk-band display
- **Recommendations:** cheapest-hours appliance advice and default appliance profiles
- **AI assistant:** plain-language explanations using the Agno agents with Groq
- **History, savings and settings:** forecast history, savings summary, today's energy mix, and the settings pages (password, delete account, dark mode, preferences)

---
[← Back to the SmartVolt README](../../README.md)
