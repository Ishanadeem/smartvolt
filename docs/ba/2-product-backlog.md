# 2. Product Backlog

The full backlog: **15 epics, 56 user stories, 220 story points**, prioritised as **15 High / 29 Medium / 12 Low**.

Each user story follows *As a … I want … so that …* and has a clear acceptance criterion. Stories were estimated in story points and delivered across 6 sprints, tracked in Jira.

**★ = a story I owned and delivered.**

## Epics at a glance

| # | Epic | Stories | Points |
|---|---|---|---|
| 1 | [Data Management](#1-data-management) | 5 | 23 |
| 2 | [Price Forecasting](#2-price-forecasting) | 5 | 21 |
| 3 | [Forecast Uncertainty](#3-forecast-uncertainty) | 3 | 16 |
| 4 | [Model Accuracy and Baselines](#4-model-accuracy-and-baselines) | 4 | 14 |
| 5 | [Recommendation Engine](#5-recommendation-engine) | 5 | 22 |
| 6 | [Battery and Solar Signals](#6-battery-and-solar-signals) | 3 | 10 |
| 7 | [Price Alerts](#7-price-alerts) | 2 | 5 |
| 8 | [AI Assistant](#8-ai-assistant) | 4 | 21 |
| 9 | [User Accounts](#9-user-accounts) | 4 | 15 |
| 10 | [Settings](#10-settings) | 4 | 10 |
| 11 | [Forecast History](#11-forecast-history) | 2 | 8 |
| 12 | [Savings Tracker](#12-savings-tracker) | 4 | 16 |
| 13 | [Greenest Hours](#13-greenest-hours) | 4 | 14 |
| 14 | [Non-Functional Requirements](#14-non-functional-requirements) | 4 | 14 |
| 15 | [Deployment](#15-deployment) | 3 | 11 |

## 1. Data Management

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| DM-01 ★ | As the project team, I want four years of Spanish energy and weather data cleaned and merged so that the model trains on reliable data. | High | Files merged on timestamp; missing values handled. | 8 | Done |
| DM-02 | As the project team, I want the cleaned data stored in a database so that the app can read it quickly. | High | Data stored in the database and queried by date. | 5 | Done |
| DM-03 | As a user, I want to pick only dates that exist in the dataset so that I never choose an invalid day. | Medium | Date picker limited to the data range. | 3 | Done |
| DM-04 ★ | As an administrator, I want to upload a new dataset so that the model can use newer data. | Medium | Admin uploads a CSV and the data is added. | 5 | Done |
| DM-05 | As a user, I want to see the data status so that I know what range is available. | Low | Row count and date range are shown. | 2 | Done |

## 2. Price Forecasting

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| PF-01 ★ | As a user, I want a 24-hour day-ahead price forecast so that I can plan my electricity use. | High | 24 hourly prices are produced for the chosen day. | 8 | Done |
| PF-02 | As a user, I want the forecast made by the N-BEATSx model so that it is accurate. | High | Model uses a 168-hour look-back for a 24-hour horizon. | 5 | Done |
| PF-03 ★ | As a user, I want to choose any day in the dataset and see its forecast. | High | Selecting a date generates its forecast. | 3 | Done |
| PF-04 ★ | As a user, I want to see the forecast as a line chart so that it is easy to read. | Medium | Forecast drawn as an hourly line chart. | 3 | Done |
| PF-05 ★ | As a user, I want to see the forecast as an hourly table so that I can check exact prices. | Medium | Forecast also shown as a 24-row table. | 2 | Done |

## 3. Forecast Uncertainty

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| FU-01 | As a user, I want a risk band around the forecast so that I know how reliable it is. | High | Monte-Carlo Dropout produces upper and lower bands. | 8 | Done |
| FU-02 ★ | As a user, I want the risk band drawn on the chart so that I can see it at a glance. | Medium | Band is shaded around the forecast line. | 3 | Done |
| FU-03 | As a user, I want the uncertainty to be well calibrated so that the band is trustworthy. | Medium | Coverage is calibrated to about 94 percent. | 5 | Done |

## 4. Model Accuracy and Baselines

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| MA-01 | As a user, I want to see the model's accuracy so that I can trust the forecast. | Medium | Page shows MAE, RMSE, MAPE and R2. | 5 | Done |
| MA-02 | As a user, I want to compare the model with a naive baseline. | Medium | Naive baseline metrics are shown for comparison. | 3 | Done |
| MA-03 | As a user, I want to compare the model with an ARX baseline. | Medium | ARX baseline metrics are shown for comparison. | 3 | Done |
| MA-04 | As a user, I want to compare the model with an LSTM baseline. | Medium | LSTM baseline metrics are shown for comparison. | 3 | Done |

## 5. Recommendation Engine

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| RE-01 ★ | As a household user, I want the cheapest hours to run my appliances so that I can lower my bill. | High | Best hours listed for each appliance. | 8 | Done |
| RE-02 | As an electric-car owner, I want the best time to charge my car so that I pay less. | High | Cheapest charging window is shown. | 3 | Done |
| RE-03 | As a user, I want to add my own device so that I can plan for appliances not in the list. | Medium | Custom device added with power and run time. | 5 | Done |
| RE-04 | As a user, I want to see how much I could save so that I know it is worth it. | Medium | Estimated savings are shown on the plan. | 3 | Done |
| RE-05 ★ | As a user, I want sensible default appliance profiles so that I can start quickly. | Medium | Common appliances have preset power and duration. | 3 | Done |

## 6. Battery and Solar Signals

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| BS-01 | As a battery or solar owner, I want buy-sell-hold signals so that I know when to charge, discharge, or wait. | Medium | Hour-by-hour BUY, SELL, HOLD grid is shown. | 5 | Done |
| BS-02 | As a battery owner, I want the best charge and discharge times so that I save the most. | Medium | Best charge and discharge hours are highlighted. | 3 | Done |
| BS-03 | As a solar owner, I want advice on using my own solar power so that I waste less. | Low | Advice on self-use of solar energy is shown. | 2 | Done |

## 7. Price Alerts

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| PA-01 | As a user, I want to be warned about price spikes so that I can avoid expensive hours. | Low | Spike hours are flagged with an alert. | 3 | Done |
| PA-02 | As a user, I want the cheapest and most expensive hours highlighted so that I can act fast. | Low | Cheapest and priciest hours are marked. | 2 | Done |

## 8. AI Assistant

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| AI-01 | As a user, I want to ask questions in plain language so that I do not need technical knowledge. | Medium | Assistant answers questions about the forecast. | 8 | Done |
| AI-02 ★ | As a user, I want the assistant to explain the forecast simply so that I understand it. | Medium | Assistant gives a plain-language summary. | 5 | Done |
| AI-03 ★ | As a user, I want the assistant powered by AI agents so that the advice is useful. | Medium | Agno agents with the Groq model produce the advice. | 5 | Done |
| AI-04 | As a user, I want a fallback if the AI is unavailable so that the app still works. | Low | A clear message is shown when the AI is offline. | 3 | Done |

## 9. User Accounts

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| UA-01 | As a user, I want to sign up so that I can have my own account. | High | Sign-up creates an account. | 5 | Done |
| UA-02 | As a user, I want to log in and stay logged in so that my data is saved. | High | Login works and the session survives a restart. | 5 | Done |
| UA-03 | As a guest, I want to use the app without an account so that I can try it quickly. | Medium | Continue-as-guest gives access without saving. | 3 | Done |
| UA-04 | As a user, I want to log out so that my account stays private on shared devices. | Low | Logout ends the session. | 2 | Done |

## 10. Settings

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| ST-01 ★ | As a user, I want to change my password so that my account stays secure. | Medium | Password can be changed from settings. | 3 | Done |
| ST-02 ★ | As a user, I want to delete my account so that I control my data. | Low | Account and its data can be deleted. | 2 | Done |
| ST-03 ★ | As a user, I want a dark mode so that the app is easier on the eyes. | Low | Dark-mode toggle changes the theme. | 3 | Done |
| ST-04 ★ | As a user, I want to manage my preferences so that the app suits me. | Low | Basic preferences can be saved. | 2 | Done |

## 11. Forecast History

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| FH-01 ★ | As a user, I want to see my past forecasts so that I can look back at them. | Medium | History page lists previous forecasts. | 5 | Done |
| FH-02 ★ | As a user, I want each forecast saved automatically so that I do not lose it. | Low | Every forecast is logged to history. | 3 | Done |

## 12. Savings Tracker

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| SA-01 ★ | As a user, I want to see how much money I have saved this week, this month and this year, so that I know SmartVolt is worth using. | High | Weekly, monthly and yearly saving totals are shown and update each day. | 5 | Done |
| SA-02 | As a user, I want a chart of my savings over the past months, so that I can see my progress over time. | Medium | A bar chart shows the money saved for at least the last six months. | 5 | Done |
| SA-03 | As a user, I want my savings split by device, so that I know which appliance saved the most. | Medium | Each device (EV, washing machine, dishwasher, battery) shows its own saving. | 3 | Done |
| SA-04 | As a user, I want to see how many days I followed the plan, so that I stay motivated to keep saving. | Low | A streak counter shows how many days the plan was followed over the last three weeks. | 3 | Done |

## 13. Greenest Hours

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| GH-01 | As a user, I want to see which hours have the cleanest electricity, so that I can use power when emissions are lowest. | High | A 24-hour view marks low-carbon hours and highlights the cleanest window of the day. | 5 | Done |
| GH-02 ★ | As a user, I want to see today's energy mix, so that I understand where my electricity is coming from. | Medium | The share of solar, wind, hydro, nuclear and gas is shown for the current day. | 3 | Done |
| GH-03 | As a user, I want to see how much CO2 I have saved, so that I can track my environmental impact. | Medium | Total CO2 saved and a simple per-action estimate are shown. | 3 | Done |
| GH-04 | As a user, I want the plan to line up the cheapest hours with the cleanest hours, so that I save money and emissions together. | Low | The advice highlights the hours that are both cheap and low-carbon. | 3 | Planned |

## 14. Non-Functional Requirements

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| NFR-01 | As a user, I want the app to respond quickly so that it is pleasant to use. | Medium | Pages and forecasts load within a few seconds. | 3 | Done |
| NFR-02 | As a user, I want my data kept safe so that my account is secure. | High | Passwords stored securely; sessions protected. | 5 | Done |
| NFR-03 | As a user, I want the app to work on phone and desktop so that I can use any device. | Medium | Interface is responsive on mobile and desktop. | 3 | Done |
| NFR-04 | As a user, I want the app to be reliable so that it is available when I need it. | Medium | App stays available online with few errors. | 3 | Done |

## 15. Deployment

> Note: a free cloud demo was used during the FYP. The current version of this repository runs locally.

| ID | User story | Priority | Acceptance criteria | Points | Status |
|---|---|---|---|---|---|
| DP-01 | As a user, I want SmartVolt hosted online so that I can reach it any time. | High | App deployed to a cloud service. | 5 | Done |
| DP-02 | As a user, I want to open the app from any device so that I am not tied to one machine. | High | App reachable over the internet on any browser. | 3 | Done |
| DP-03 | As the team, I want free hosting so that the project has no running cost. | Medium | A lightweight service runs on a free tier. | 3 | Done |

---
[← Back to BA docs](README.md)
