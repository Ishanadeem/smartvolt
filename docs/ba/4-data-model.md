# 4. Data Model (ERD and Data Dictionary)

SmartVolt stores its data in a small SQLite database with five main tables.

## Entity-relationship diagram

```mermaid
erDiagram
    MARKET_HISTORY ||--o{ FORECAST : "is predicted by"
    MODEL_METRICS ||--o{ FORECAST : "scores"
    MODEL_METRICS ||--o{ RUN_LOG : "is used by"
    RUN_LOG ||--|{ LIVE_FORECAST : "produces 24 rows"

    MARKET_HISTORY {
        int Id PK
        datetime Timestamp
        decimal PriceActual
        decimal PriceDayAhead
        decimal TotalLoad
        decimal TempC
        decimal GenSolar
        decimal GenWind
    }
    FORECAST {
        int Id PK
        datetime Cutoff
        datetime Timestamp
        decimal YActual
        decimal YPred
        varchar Model
    }
    MODEL_METRICS {
        int Id PK
        varchar Model
        decimal MAE
        decimal RMSE
        decimal MAPE
        decimal R2
        int TestHours
        datetime EvaluatedAt
    }
    RUN_LOG {
        int RunId PK
        datetime RunTime
        date TargetDay
        varchar Source
        decimal MeanForecast
        int NHours
    }
    LIVE_FORECAST {
        int Id PK
        int RunId FK
        int Hour
        decimal Forecast
        decimal Lower
        decimal Upper
        decimal RiskBand
        varchar Source
        date TargetDay
    }
```

## What each table is for

| Table | Purpose |
|---|---|
| **MARKET_HISTORY** | Cleaned hourly Spanish market data: actual and day-ahead price, total load, temperature, solar and wind generation |
| **FORECAST** | Every back-test prediction: when it was made, the hour predicted, the actual price and the predicted price |
| **MODEL_METRICS** | Accuracy of each model on held-out data (MAE, RMSE, MAPE, R²) |
| **RUN_LOG** | One row for each forecast a user runs: when, for which day, which data source, average price |
| **LIVE_FORECAST** | The 24 hourly rows of one run, with the forecast, lower / upper bounds and risk band |

## Data dictionary

| Table | Column | Description | Type | Values |
|---|---|---|---|---|
| MARKET_HISTORY | Id | Unique row ID | Int (PK) | Auto |
| | Timestamp | Hour of the record | Datetime | ISO 8601 |
| | PriceActual | Settled market price | Decimal(10,2) | EUR/MWh |
| | PriceDayAhead | Day-ahead price | Decimal(10,2) | EUR/MWh |
| | TotalLoad | System demand | Decimal(10,2) | MW |
| | TempC | Temperature | Decimal(5,2) | °C |
| | GenSolar | Solar generation | Decimal(10,2) | MW |
| | GenWind | Wind generation | Decimal(10,2) | MW |
| FORECAST | Id | Unique row ID | Int (PK) | Auto |
| | Cutoff | Forecast cut-off time | Datetime | ISO 8601 |
| | Timestamp | Forecast hour | Datetime | ISO 8601 |
| | YActual | Actual price | Decimal(10,2) | EUR/MWh |
| | YPred | Predicted price | Decimal(10,2) | EUR/MWh |
| | Model | Model used | Varchar(50) | e.g. N-BEATSx |
| MODEL_METRICS | Id | Unique row ID | Int (PK) | Auto |
| | Model | Model name | Varchar(50) | Text |
| | MAE | Mean absolute error | Decimal(10,4) | ≥ 0 |
| | RMSE | Root mean squared error | Decimal(10,4) | ≥ 0 |
| | MAPE | Mean absolute % error | Decimal(6,2) | Percent |
| | R2 | R-squared score | Decimal(5,4) | ≤ 1 |
| | TestHours | Hours in test set | Int | Positive |
| | EvaluatedAt | Evaluation time | Datetime | ISO 8601 |
| RUN_LOG | RunId | Unique run ID | Int (PK) | Auto |
| | RunTime | When the run happened | Datetime | ISO 8601 |
| | TargetDay | Day forecasted | Date | A valid date |
| | Source | Input data source | Varchar(20) | built-in / uploaded |
| | MeanForecast | Average forecast price | Decimal(10,2) | EUR/MWh |
| | NHours | Hours forecast | Int | Usually 24 |
| LIVE_FORECAST | Id | Unique row ID | Int (PK) | Auto |
| | RunId | Parent run | Int (FK) | → RUN_LOG |
| | Hour | Hour of the day | Int | 0–23 |
| | Forecast | Forecast price | Decimal(10,2) | EUR/MWh |
| | Lower | Lower risk bound | Decimal(10,2) | EUR/MWh |
| | Upper | Upper risk bound | Decimal(10,2) | EUR/MWh |
| | RiskBand | Uncertainty (±) | Decimal(10,2) | ≥ 0 |
| | Source | Input data source | Varchar(20) | built-in / uploaded |
| | TargetDay | Day forecasted | Date | A valid date |

---
[← Back to BA docs](README.md)
