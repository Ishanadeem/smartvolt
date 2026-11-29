# 5. Requirements Traceability

Traceability shows that every requirement was designed into a screen and checked by a test.

## Screens (prototype IDs)
The UI was designed in Figma first, as 12 screens:

| PID | Screen | PID | Screen |
|---|---|---|---|
| PID1 | Sign in | PID7 | Greenest hours |
| PID2 | Sign up | PID8 | AI assistant |
| PID3 | Home | PID9 | Accuracy and track record |
| PID4 | Price forecast | PID10 | Your devices |
| PID5 | Money-saving plan | PID11 | Settings |
| PID6 | Savings tracker | PID12 | Settings (dark mode) |

## Requirements → screens

| Requirement | Screen(s) | Requirement | Screen(s) |
|---|---|---|---|
| DM-01 | — (backend) | AI-02 | PID8 |
| DM-02 | — (backend) | AI-03 | PID8 |
| DM-03 | PID4 | AI-04 | PID8 |
| DM-04 | PID4 | UA-01 | PID2 |
| DM-05 | PID3 | UA-02 | PID1 |
| PF-01 | PID3, PID4 | UA-03 | PID1, PID11 |
| PF-02 | — (model) | UA-04 | PID11 |
| PF-03 | PID4 | ST-01 | PID11 |
| PF-04 | PID4 | ST-02 | PID11 |
| PF-05 | PID4 | ST-03 | PID11 |
| FU-01 | PID4 | ST-04 | PID12 |
| FU-02 | PID9 | FH-01 | PID9 |
| FU-03 | PID4 | FH-02 | PID9 |
| MA-01 | PID9 | SA-01 | PID6 |
| MA-02 | PID9 | SA-02 | PID6 |
| MA-03 | PID9 | SA-03 | PID6 |
| MA-04 | PID9 | SA-04 | PID6 |
| RE-01 | PID5 | GH-01 | PID7 |
| RE-02 | PID5 | GH-02 | PID7 |
| RE-03 | PID5, PID10 | GH-03 | PID7 |
| RE-04 | PID5, PID6 | GH-04 | PID7 |
| RE-05 | PID10 | NFR-01 to NFR-04 | — (non-functional) |
| BS-01 | PID5 | DP-01 to DP-03 | — (deployment) |
| BS-02 | PID5 | | |
| BS-03 | PID5 | | |
| PA-01 | PID3, PID4 | | |
| PA-02 | PID4 | | |
| AI-01 | PID8 | | |

"—" means the requirement has no screen of its own (backend, model or non-functional work).

## Requirements → test cases
All **56** requirements were mapped to at least one of the **23 test cases** written during the six sprints.

| Measure | Result |
|---|---|
| Requirements covered by a screen or backend component | 56 / 56 |
| Requirements covered by a test case | 56 / 56 |

## Model accuracy (held-out data)
Tested on the last 30% of the 2015–2018 data (10,512 hourly prices) that the model never saw during training.

| Model | MAE (€/MWh) | RMSE (€/MWh) | MAPE | R² |
|---|---|---|---|---|
| Naive persistence | 5.43 | 7.98 | 10.30% | 0.584 |
| ARX (linear) | 4.70 | 6.39 | 8.90% | 0.733 |
| LSTM | 4.44 | 6.57 | 8.72% | 0.718 |
| **N-BEATSx (SmartVolt)** | **4.31** | **6.04** | **8.02%** | **0.761** |

---
[← Back to BA docs](README.md)
