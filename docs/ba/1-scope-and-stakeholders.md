# 1. Problem, Scope and Stakeholders

## Problem statement
Electricity in Spain is priced hour by hour on the day-ahead market, and prices swing with demand,
weather and how much solar and wind power is available. Most households can't easily tell when
power is cheap or expensive, so they often run heavy appliances at the most expensive times.
Research forecasts exist, but they are just lines of numbers that ordinary users can't act on.

**SmartVolt** forecasts tomorrow's prices and turns them into simple, money-saving advice.

## Objectives
1. Clean and combine four years (2015–2018) of Spanish electricity and weather data
2. Build an N-BEATSx model that forecasts the next 24 hours of prices
3. Prove its accuracy against naive, ARX and LSTM baselines
4. Show how sure each forecast is with a risk band (Monte-Carlo Dropout)
5. Recommend the cheapest times for appliances, EV charging and home batteries
6. Show money saved over time and the lowest-carbon hours
7. Explain everything in plain language through an AI assistant
8. Bring it all together in one web app

## Scope

| In scope | Out of scope |
|---|---|
| Cleaning and combining 2015–2018 Spanish market and weather data | Live intraday electricity trading |
| Training and testing the N-BEATSx 24-hour forecast | Markets in other countries |
| Risk band for every forecast | Switching appliances on or off automatically (advice only) |
| Appliance, EV and battery recommendations | Connecting to electricity bills, smart meters or payments |
| AI assistant that explains the forecast | |
| Savings tracker and greenest-hours view | |
| Web app with accounts, history and settings | |

## Stakeholders

| Stakeholder | Role / interest |
|---|---|
| **Household users** | View the forecast and follow the advice on the cheapest times to use electricity |
| **Solar, battery and EV owners** | Use charging and buy / sell / hold advice to get more value from their equipment |
| **Project team** (3 students) | Design, build, train and test the system |
| **Project supervisor / Product Owner** | Guides the project, reviews progress and gives feedback each sprint |
| **Data providers** (OMIE market data, weather data) | Supply the historical price and weather data |
| **Grid operators and society** | Benefit when demand moves to cheaper, cleaner hours |

## Actors (who uses the system)

| Actor | What they do |
|---|---|
| **Household user** | Logs in, picks a day, sees the 24-hour forecast and risk band, gets appliance advice, uses the AI assistant, sees saved history |
| **Guest user** | Uses the forecast and advice without an account, but can't save history or settings |
| **Solar / battery / EV owner** | Gets buy / sell / hold signals and the best charge and discharge times |
| **Administrator** | Uploads new datasets, re-trains the model and checks model accuracy |
| **Groq LLM service** *(supporting actor)* | External AI service the assistant uses to answer in plain language |

## External dependencies

| System | Used for |
|---|---|
| Spanish electricity and weather datasets | Training and testing data |
| Groq API (large language model) | Plain-language answers from the AI agents |
| NeuralForecast, PyTorch, FastAPI | Running the model and the web app |
| GitHub, Jira, Slack | Code, sprint tracking and team communication |

## Feature comparison with similar products

| Feature | Octopus Agile | Tibber | OMIE / ENTSO-E | **SmartVolt** |
|---|---|---|---|---|
| Own deep-learning price forecast | ✗ | ✗ | ✗ | ✓ |
| Built for the Spanish market | ✗ | Partial | ✓ | ✓ |
| Shows forecast uncertainty (risk band) | ✗ | ✗ | ✗ | ✓ |
| Cheapest-hours appliance advice | Partial | ✓ | ✗ | ✓ |
| EV charging advice | ✓ | ✓ | ✗ | ✓ |
| Battery / solar buy-sell-hold signals | Partial | Partial | ✗ | ✓ |
| Plain-language AI assistant | ✗ | ✗ | ✗ | ✓ |
| Works without a supplier account | ✗ | ✗ | ✓ | ✓ |
| Tracks money saved over time | ✗ | Partial | ✗ | ✓ |
| Shows cleanest / low-carbon hours | ✗ | Partial | ✗ | ✓ |

---
[← Back to BA docs](README.md)
