# Iceland Economic Analytics

A Microsoft Fabric project that loads eight economic indicators for Iceland from two public APIs, checks them, models them in a data warehouse, and shows them in a Power BI report and a Fabric app.

[Report](#report) · [Fabric app](#fabric-app) · [Data](#data) · [Architecture](#architecture) · [Pipeline](#pipeline) · [Warehouse](#warehouse) · [Semantic model](#semantic-model) · [Design decisions](#design-decisions) · [How to run](#how-to-run)

---

## Report

![Key indicators](assets/dashboard_overview.png)

**Key indicators.** Eight KPI cards with the latest value, its month and the value one year earlier. Below them, inflation and the key interest rate over time, then unemployment, GDP growth and exchange rates. A filter limits the page to the chosen periods.

![Period comparison](assets/dashboard_comparison.png)

**Period comparison.** Highest and lowest values in each analysis period, and the house price and wage indexes over time.

![Explore data](assets/dashboard_explore.png)

**Explore data.** Pick any range of years and any of the eight indicators, and read the published values month by month.

The report shows the data without commentary. Area charts start at zero, chart tooltips add the value one year earlier, and every chart, card, table and filter has alt text.

---

## Fabric App

![Fabric app overview with eight indicator cards and four charts](assets/app_overview.png)

**The report's three pages as a Fabric app.** Built with React, TypeScript and the Rayfin SDK, and hosted in Fabric with [Fabric Apps](https://learn.microsoft.com/fabric/apps/overview). It queries the same semantic model as the report, so both use the same measures.

<p align="center">
  <img src="assets/app_comparison.png" width="47%" alt="Period Comparison page with a table of peaks and two charts">
  <img src="assets/app_explore.png" width="35.5%" alt="Explore Data page with a year range, an indicator picker, a chart and a monthly table">
  <img src="assets/app_phone.png" width="13.5%" alt="Overview page on a phone">
</p>

**Period comparison, explore data and the phone layout.**

- **Interactive.** Choosing an analysis period or a range of years filters the values shown.
- **No substitute values.** If a query fails, the app shows the error instead of a number.
- **Private.** Users sign in with Fabric, so there is no link to the app or its code here.

---

## Data

| Indicator | Source | Unit |
|---|---|---|
| Inflation: consumer price index, 12-month change | Central Bank of Iceland (XML API) | % |
| Key interest rate | Central Bank of Iceland | % per year |
| Unemployment rate, Labour Force Survey (trend) | Statistics Iceland (PX-Web API) | % |
| GDP, annual change by quarter (gross domestic product) | Statistics Iceland | % |
| Exchange rate, EUR (monthly average of daily rates) | Central Bank of Iceland | ISK per EUR |
| Exchange rate, USD (monthly average of daily rates) | Central Bank of Iceland | ISK per USD |
| Market price index of residential housing, whole country | Statistics Iceland | Index |
| Wage index, monthly | Statistics Iceland | Index |

The values are shown as published. The only processing is a monthly average of the daily exchange rates and the last key interest rate in each month. Central Bank series start in 1990 and the others where the source starts. Each source publishes on its own schedule, so the latest month differs between indicators.

`dim_date[analysis_period]` groups months into three comparison periods: `2008-2011`, `2020-2021` and `2022-now`. All other months are `Other`.

---

## Architecture

```mermaid
flowchart LR
    subgraph LH["lh_iceland_economy · Spark"]
        B["<b>Bronze</b><br/>raw API data"] --> S["<b>Silver</b><br/>cleaned Delta tables"]
        S --> C{"Silver quality check<br/>silver.dq_logs"}
    end
    subgraph WH["wh_iceland_economy · T-SQL"]
        G["<b>Gold</b><br/>star schema"] --> Q{"Gold quality gate"}
    end
    C -- "pass · three-part names" --> G
    C -. "fail · pipeline stops" .-> F1["Gold not loaded"]
    Q -- "pass · commit" --> SM["Direct Lake<br/>semantic model"]
    Q -. "fail · rollback" .-> F2["Gold unchanged"]
    SM --> R["Power BI report"]
    SM --> A["Fabric app"]

    classDef bronze fill:#f4e3d3,stroke:#b87333,color:#333
    classDef silver fill:#e6e9ee,stroke:#7a8594,color:#333
    classDef gold fill:#fbf0c4,stroke:#c9a227,color:#333
    classDef consume fill:#dcebf7,stroke:#3a7ca5,color:#333
    classDef fail fill:#fbe3e3,stroke:#c0392b,color:#333
    class B bronze
    class S,C silver
    class G,Q gold
    class SM,R,A consume
    class F1,F2 fail
```

| Layer | Where | What it does |
|---|---|---|
| Bronze | Lakehouse, PySpark | Raw API responses, stored as published. Every load is kept |
| Silver | Lakehouse, Spark SQL | Typed values, one row per observation, always the latest version |
| Gold | Warehouse, T-SQL | Star schema, loaded and checked in one transaction |
| Semantic model | Direct Lake | 39 measures and a field parameter |

---

## Pipeline

![Pipeline](assets/pipeline.png)

- **Load.** Each run appends a new load to Bronze: the last two months from the Central Bank and the whole history from Statistics Iceland. Silver keeps the latest version of each observation, so revisions replace older values and nothing is duplicated. The parameter `load_mode` can be set to `full` to rebuild Bronze from the start.
- **Silver check.** Each Silver notebook counts rows it can't read and series that are missing from the latest load, and logs the result to `silver.dq_logs`. If it finds any, the run stops before Gold.
- **Gold load.** `gold.load_gold` runs only when all three Silver notebooks succeed, and has its own [quality gate](#warehouse).
- **Failures.** An email alert is sent, and `fail_run` marks the run as failed. Without that step the run would show as succeeded, because the alert handles the error.
- **Retries and timeouts.** The API notebooks retry once, and every activity with a time limit stops after one hour.

The definition is in [`pipeline/`](pipeline), with IDs, the connection and the alert recipient replaced by placeholders.

---

## Warehouse

```mermaid
erDiagram
    dim_date {
        int date_key PK
        date full_date
        smallint year_num
        varchar quarter_label
        int year_month_key
        varchar analysis_period
    }
    fact_economic_indicators_monthly {
        int date_key PK, FK
        float inflation_12m_pct
        float key_interest_rate_pct
        float unemployment_rate_pct
        float isk_per_eur
        float isk_per_usd
        float house_price_index
        float wage_index
    }
    fact_gdp_quarterly {
        int date_key PK, FK
        float gdp_growth_yoy_pct
    }

    dim_date ||--o{ fact_economic_indicators_monthly : date_key
    dim_date ||--o{ fact_gdp_quarterly : date_key
```

There is one fact table per grain, so quarterly GDP is never placed on a monthly row. Both share `dim_date` and join on the first day of their period. Percentages are stored as percentage points (9.25 = 9.25%), and a NULL means that the source has no value for that month.

**Quality gate.** The load and its checks run in one transaction. The checks cover duplicates, keys, value ranges, missing indicators and completeness. If one fails, everything rolls back and Gold keeps the last good data. An indicator that has stopped updating is logged as `WARNING` in `gold.dq_logs`, but doesn't stop the others.

**Security.** [`04_security.sql`](warehouse/04_security.sql) creates two roles: `gold_reader` can only read the star schema, and `gold_loader` can only run the load. The Direct Lake model reads the Delta files directly and doesn't apply these roles, so access to the model and report is controlled with workspace roles and model permissions.

---

## Semantic Model

![Semantic model](assets/semantic_model.png)

A Direct Lake on OneLake model with single-direction relationships from `dim_date` to each fact table. Fact columns are hidden, so reports use only the measures, which are defined in [`semantic_model/`](semantic_model).

| Folder | Measures | Definition |
|---|---|---|
| Indicators | `Inflation (12-Month)`, `Key Interest Rate`, `Unemployment Rate`, `GDP Growth (YoY)`, `ISK/EUR Rate`, `ISK/USD Rate`, `House Price Index`, `Wage Index` | The indicator's value, as defined in [Data](#data) |
| Latest | `… (Latest)` | Value in the latest month or quarter with data, within the current filters |
| Latest | `… (Latest Month)`, `GDP Growth (Latest Quarter)` | That period as text, for example `Sep 2026` or `Q2 2026`, for KPI cards |
| Latest | `Wage Index (Latest Text)` | The latest wage index formatted as text, because the card visual abbreviates large numbers (1157.7 as 1.2K) |
| Latest | `… (Year Earlier)` | The value one year before the latest period, as text with its month or quarter, for example `Dec 2025: 4.5%` |
| Period Comparison | `Peak Inflation`, `Peak Key Interest Rate`, `Peak Unemployment Rate`, `Peak ISK/EUR`, `Lowest GDP Growth` | Highest or lowest value in the selected period |

`Indicator` is a field parameter that switches the measure in the chart on the Explore data page. It holds no data, so it isn't connected to the other tables.

---

## Design Decisions

| Decision | Why |
|---|---|
| Bronze and Silver in a lakehouse, Gold in a warehouse | Spark suits API ingestion and T-SQL suits a star schema with transactions. This is Microsoft's [Pattern 2](https://learn.microsoft.com/fabric/onelake/onelake-medallion-lakehouse-architecture#deployment-model) |
| Direct Lake, not Import or DirectQuery | No refresh step: the model reads committed Gold data |
| Checks inside the load transaction | Direct Lake shows committed data right away, so bad rows must never be committed |
| Every load is kept in Bronze | Sources revise published values, and this keeps a history of what they published |
| One workspace | The warehouse can read Silver in place, and the notebooks can share a Spark session |

**Checked by hand.** When the model was built, the loaded values for all eight indicators were compared with the sources, and the measures were compared with the Gold tables.

**Limitations.** There are no automated tests of the code, rejected rows are counted but not stored, the warehouse roles have not been tested with a separate user, and `dim_date` ends in 2030.

---

## Project Structure

```text
notebooks/        Bronze (PySpark) and Silver (Spark SQL)
pipeline/         Pipeline definition
warehouse/        T-SQL scripts, numbered in run order
semantic_model/   Measures, field parameter and relationships in TMDL
report/           Report theme
assets/           Screenshots
```

---

## How to Run

You need a Fabric workspace on a trial or paid capacity.

1. **Lakehouse.** Create `lh_iceland_economy` with **Lakehouse schemas** on. Import the six notebooks and set it as their default lakehouse.
2. **Spark.** In the workspace's Spark settings, turn on high concurrency for pipelines that run multiple notebooks.
3. **Pipeline.** Create `pl_load_iceland_economy` with the six notebooks in the order shown under [Pipeline](#pipeline). Give them all the session tag `iceland_economy`, and pass the parameter `load_mode` (default `incremental`) to the two Bronze notebooks. Run it once to fill Bronze and Silver.
4. **Warehouse.** Create `wh_iceland_economy` in the same workspace and run the scripts `01` to `04` in order. Add `gold.load_gold`, the email alert and the Fail activity to the pipeline, and run it again.
5. **Semantic model.** Create the Direct Lake model `sm_iceland_economy` on the three star schema tables. In TMDL view, apply `relationships`, `measures_1_base`, `measures_2_derived` and `field_parameter`, in that order. Refresh the model, mark `dim_date` as the date table and hide the fact columns.
6. **Report.** Build `rpt_iceland_economy` on the model with the theme in [`report/`](report).
