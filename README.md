# Iceland Economic Analytics

A Microsoft Fabric project that loads monthly economic indicators for Iceland from the Central Bank of Iceland and Statistics Iceland, models them in a Fabric Data Warehouse, and serves them through a Direct Lake semantic model and a Power BI report.

The project covers the whole flow: ingestion from two public APIs, repeatable loads, quality checks that stop bad data before it reaches the report, least-privilege security, and a semantic model defined in code.

| What's in it | Where |
|---|---|
| Eight indicators from two public APIs | [Data](#data) |
| Medallion architecture: lakehouse for Bronze and Silver, warehouse for Gold | [Architecture](#architecture) |
| API ingestion with history kept in Bronze, and Spark transformations | [`notebooks/`](notebooks) |
| Bronze and Silver Delta tables in a lakehouse | [Lakehouse](#lakehouse) |
| Data quality check in Silver | [`notebooks/silver/`](notebooks/silver) |
| Orchestration: pipeline DAG with shared Spark session | [Pipeline](#pipeline), [`pipeline/`](pipeline/) |
| Star schema, T-SQL load procedures, transactions | [`warehouse/01–03`](warehouse) |
| Data quality gate with rollback in Gold | [`warehouse/03_validate_and_run.sql`](warehouse/03_validate_and_run.sql) |
| Least-privilege security and monitoring | [`warehouse/04_security.sql`](warehouse/04_security.sql), [`05_monitoring.sql`](warehouse/05_monitoring.sql) |
| Direct Lake semantic model, DAX and TMDL | [`semantic_model/`](semantic_model) |
| Power BI report | [Report](#report) |
| Design decisions and data validation | [Design Decisions](#design-decisions), [Data Validation](#data-validation) |
| Naming conventions | [Naming](#naming) |
| Setup steps | [How to Run](#how-to-run) |

---

## Data

Eight indicators, monthly, with the full history each source publishes (Central Bank series from 1990):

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

No derived indicators: the only processing is a monthly average of daily exchange rates and the last key interest rate in each month. Each source publishes on its own schedule (GDP about two months after the quarter ends), so the latest month differs between indicators.

`dim_date[analysis_period]` groups months into three comparison periods, labelled by year: `2008-2011`, `2020-2021` and `2022-now`; all other months are `Other`. The last period is open-ended, so new months join it without a yearly edit.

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

    classDef bronze fill:#f4e3d3,stroke:#b87333,color:#333
    classDef silver fill:#e6e9ee,stroke:#7a8594,color:#333
    classDef gold fill:#fbf0c4,stroke:#c9a227,color:#333
    classDef consume fill:#dcebf7,stroke:#3a7ca5,color:#333
    classDef fail fill:#fbe3e3,stroke:#c0392b,color:#333
    class B bronze
    class S,C silver
    class G,Q gold
    class SM,R consume
    class F1,F2 fail
```

| Layer | Item | Notes |
|---|---|---|
| Bronze | Lakehouse | PySpark: raw API responses, stored as-is |
| Silver | Lakehouse | Spark SQL: typed, deduplicated Delta tables, loaded with `MERGE`; each notebook logs a quality check to `silver.dq_logs` |
| Gold | Warehouse | T-SQL: Kimball star schema: one conformed date dimension, one fact table per grain; reads Silver in place with three-part names |
| Semantic model | Direct Lake | 39 DAX measures and a field parameter, defined in TMDL |
| Consumption | Power BI | Measures in the report |

This is Microsoft's [Pattern 2](https://learn.microsoft.com/fabric/onelake/onelake-medallion-lakehouse-architecture#deployment-model): Bronze and Silver in a lakehouse, Gold in a warehouse. Microsoft also suggests a separate workspace per layer for governance. Here everything is in one workspace and Bronze and Silver are schemas in one lakehouse, for two reasons: the warehouse reads Silver with three-part names, which work within a workspace, and the pipeline's notebooks can share one Spark session only when they have the same default lakehouse.

### Pipeline

`pl_load_iceland_economy` runs the whole load as one dependency graph. The exported definition is in [`pipeline/pl_load_iceland_economy.json`](pipeline/pl_load_iceland_economy.json); item and workspace IDs, the connection and the alert recipient are replaced by placeholders.

```mermaid
flowchart LR
    A[nb_bronze_setup] --> B[nb_bronze_central_bank]
    A --> C[nb_bronze_statistics_iceland]
    B --> D[nb_silver_central_bank]
    C --> E[nb_silver_statistics_gdp]
    C --> F[nb_silver_statistics_monthly]
    D & E & F --> G[gold.load_gold]
    G -- on failure --> H[alert] --> I[fail_run]
```

- **One Spark session.** High concurrency for pipelines is on, and every notebook activity has the same session tag, so the notebooks share one session. A trial capacity has no Spark job queue, so separate sessions that overlap would fail with HTTP 430.
- **Parallel where possible.** The two Bronze notebooks run side by side; each Silver notebook starts when its Bronze table is ready.
- **Append, then deduplicate.** The pipeline parameter `load_mode` (`incremental` or `full`) is passed to both Bronze notebooks. An incremental run appends a new load: Central Bank series from the latest date in Bronze minus two months, and the whole published history from Statistics Iceland, because the tables are small and a revision can change any period. `full` overwrites the Bronze tables instead. Silver keeps the latest version of each observation, so revisions replace older values and re-reads never duplicate rows.
- **Retries and timeouts.** The two API notebooks retry once after 60 seconds, and every activity times out after one hour.
- **Quality check in Silver.** After its `MERGE`, each Silver notebook checks the latest load in Bronze (the newest `ingested_at`): it counts the rows it cannot use (unparseable date or value) and the source series that are missing from that load, writes the result to `silver.dq_logs` (created by `nb_bronze_setup`) and fails if either is found. Because `gold.load_gold` runs only when all three Silver notebooks succeed, a failed check stops the load before Gold. Only the latest load is checked because Bronze keeps every load: old rows would otherwise hide a series that has stopped arriving (for example renamed at the source), and one old bad row would fail every later run. The check has already caught a real change: the Central Bank renamed its key interest rate series in November 2026, the load stopped before Gold, and Silver now reads both names.
- **All or nothing in Gold.** `gold.load_gold` is a stored procedure activity that runs only when all three Silver notebooks succeed.
- **Failure alert.** If `gold_load` fails or is skipped (an earlier notebook failed), an Office 365 email activity sends an alert with the run ID and the time. The recipient is a placeholder in the exported definition.
- **Failed runs show as failed.** A failure that is handled by an on-failure path counts as handled, so without another step the run would show as Succeeded in Monitor even though Gold wasn't loaded. A Fail activity, `fail_run`, runs after the alert (whether the email was sent or not) and marks the run as Failed.

![Pipeline](assets/pipeline.png)

---

## Lakehouse

`lh_iceland_economy` holds Bronze and Silver as two schemas. `nb_bronze_setup` makes sure the schemas and `silver.dq_logs` exist at the start of every run.

| Table | Written by | Contents |
|---|---|---|
| `bronze.central_bank_raw` | `nb_bronze_central_bank` | Central Bank XML series as published (rates, CPI, exchange rates), with `ingested_at` |
| `bronze.statistics_iceland_raw` | `nb_bronze_statistics_iceland` | One row per Statistics Iceland observation; `dataset` is `gdp`, `hpi`, `wage_index` or `unemployment_rate` |
| `silver.central_bank_indicators` | `nb_silver_central_bank` | One row per date and metric: `policy_rate`, `cpi`, `iskeur`, `iskusd` |
| `silver.gdp_indicators` | `nb_silver_statistics_gdp` | One row per quarter, dated to the quarter's first day |
| `silver.statistics_monthly_indicators` | `nb_silver_statistics_monthly` | One row per month and metric: `hpi`, `wage_index`, `unemployment_rate` |
| `silver.dq_logs` | the three Silver notebooks | One row per notebook run: rows in, rows rejected, missing series, `PASSED` or `FAILED` |

Bronze keeps the raw values and appends on incremental runs. Each Silver notebook parses the dates, keeps the latest ingested version of each observation with `ROW_NUMBER()` and writes it with a `MERGE` that updates a row only when its value changed.

To read the Silver quality log, run `SELECT * FROM silver.dq_logs ORDER BY run_timestamp DESC LIMIT 10;` in the lakehouse SQL endpoint or a notebook.

---

## Warehouse

| Script | Contents |
|---|---|
| [`01_tables.sql`](warehouse/01_tables.sql) | `gold` schema, `dim_date`, two fact tables, `dq_logs`; keys declared `NOT ENFORCED` |
| [`02_load_procedures.sql`](warehouse/02_load_procedures.sql) | One `MERGE` procedure per table; the monthly fact pivots one row per indicator into one column per indicator; only changed rows are rewritten |
| [`03_validate_and_run.sql`](warehouse/03_validate_and_run.sql) | Quality gate and `gold.load_gold` |
| [`04_security.sql`](warehouse/04_security.sql) | Roles `gold_reader` (star schema only) and `gold_loader` (run the load only) |
| [`05_monitoring.sql`](warehouse/05_monitoring.sql) | Load history, slowest statements and failures from Query Insights and `dq_logs` |

**Quality gate.** `gold.load_gold` runs all loads and the checks in one transaction. `gold.validate_gold` checks one row per month and per quarter, keys on the first day of the period, referential integrity to `dim_date`, value ranges per column, that every indicator has data, volume and completeness. It also checks that each indicator's latest period is recent enough for its publishing schedule (one month behind for the key interest rate and exchange rates, two for inflation, three for unemployment, house prices and wages, two quarters for GDP). A source that stops publishing shows up here, because its old rows pass the other checks. A stale indicator is logged as `WARNING` in `gold.dq_logs` but doesn't roll back the load, so the indicators that did update still reach the report. If any other check fails, the transaction rolls back, the failure is logged to `gold.dq_logs` and the error is re-thrown so the pipeline fails. This matters with Direct Lake: the model picks up committed data automatically, so bad rows must never be committed.

**Fabric Warehouse notes.** Text is `varchar` (UTF-8), timestamps `datetime2(6)`, keys `NOT ENFORCED` (integrity is checked in the gate), and the date spine uses a cross join instead of a recursive CTE.

### Star schema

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

Designed after Kimball's dimensional modelling rules:

| Rule | How it's applied |
|---|---|
| One grain per fact table | Monthly indicators and quarterly GDP are separate periodic snapshots, so GDP is never placed on a monthly row |
| Dense facts as columns | Each indicator has a value in every period it covers, so each is a column named with its unit (`_pct`, `isk_per_`, `_index`) rather than rows in a generic value column |
| Conformed date dimension | One day-grain `dim_date` serves both facts and is the model's date table; facts join on the first day of their month or quarter |
| Only real dimensions | Source and units belong to the indicator, not to each row, so they're documented on the columns and measures instead of in single-row dimensions |
| Non-additive facts | Rates and indexes are averaged over time, never summed; peaks and lows use `MAX` and `MIN` |

Percentages are stored as percentage points (9.25 = 9.25%). A NULL means the source hasn't published that month yet, or the series starts later (unemployment from 2003).

---

## Semantic Model

`sm_iceland_economy` is a Direct Lake on OneLake model on the three `gold` tables with 39 measures, built on three rules:

- **Star schema** with many-to-one, single-direction relationships from each fact to `dim_date`, which is marked as the date table.
- **Explicit measures only.** Fact columns and keys are hidden, so reports use the measures and their formats.
- **Defined in code.** [`measures_1_base.tmdl`](semantic_model/measures_1_base.tmdl) and [`measures_2_derived.tmdl`](semantic_model/measures_2_derived.tmdl) are TMDL scripts that create every measure with its format string, display folder and description (two steps, because derived measures reference the base measures); [`field_parameter.tmdl`](semantic_model/field_parameter.tmdl) adds the indicator chooser; [`relationships.tmdl`](semantic_model/relationships.tmdl) adds the relationships if the model didn't detect them.

| Folder | Measures | Definition |
|---|---|---|
| Indicators | `Inflation (12-Month)`, `Key Interest Rate`, `Unemployment Rate`, `GDP Growth (YoY)`, `ISK/EUR Rate`, `ISK/USD Rate`, `House Price Index`, `Wage Index` | The indicator's value, as defined in [Data](#data) |
| Latest | `… (Latest)` | Value in the latest month or quarter with data, within the current filters |
| Latest | `… (Latest Month)`, `GDP Growth (Latest Quarter)` | That period as text, for example `Sep 2026` or `Q2 2026`, for KPI cards |
| Latest | `Wage Index (Latest Text)` | The latest wage index formatted as text, because the card visual abbreviates large numbers (1157.7 as 1.2K) |
| Latest | `… (Year Earlier)` | The value one year before the latest period, as text with its month or quarter, for example `Dec 2025: 4.5%` |
| Period Comparison | `Peak Inflation`, `Peak Key Interest Rate`, `Peak Unemployment Rate`, `Peak ISK/EUR`, `Lowest GDP Growth` | Highest or lowest value in the selected period |

The field parameter `Indicator` switches the measure in the chart on the Explore data page, and its measure `Selected Indicator` is the chart's title.

![Semantic model](assets/semantic_model.png)

**Security note.** The SQL roles in [`04_security.sql`](warehouse/04_security.sql) protect the warehouse. A Direct Lake on OneLake model reads the Delta files directly and does not apply them, so access to the model and report is controlled with workspace roles and model permissions.

The roles were applied to the warehouse and the grants checked with the script's permissions query: `gold_reader` has `SELECT` on the `gold` schema with `DENY` on `gold.dq_logs`, and `gold_loader` can execute `gold.load_gold`. Access with a non-admin test user was not tested.

---

## Design Decisions

| Decision | Why |
|---|---|
| Bronze and Silver in a lakehouse, Gold in a warehouse | Spark suits API ingestion and Delta merges; T-SQL suits a governed star schema with transactions, and the warehouse reads Silver in place |
| Direct Lake on OneLake, not Import or DirectQuery | No refresh step and no DirectQuery fallback: the model reads committed Gold data, so the quality gate decides what reports show |
| Quality check in each Silver notebook | Bad rows or a missing source series fail the notebook, so the load stops before Gold, and every run leaves a row in `silver.dq_logs` |
| Quality gate with rollback in `gold.load_gold` | With Direct Lake a bad commit is visible immediately, so checks run inside the load transaction and a failure leaves Gold unchanged |
| Day-grain `dim_date` for monthly and quarterly facts | One conformed date table keeps time intelligence and the period filter simple; facts join on the first day of their period |
| One fact table per grain | GDP is quarterly and the other indicators are monthly, so GDP is not repeated on monthly rows |
| Append each load to Bronze, deduplicate in Silver | Sources revise published values; keeping every load and taking the latest version in Silver picks up revisions and leaves a history of what each source published |
| One workspace and one lakehouse with schemas | Three-part names in the warehouse work within a workspace, and notebooks in one pipeline session need the same default lakehouse |
| Measures in TMDL scripts in Git | The model's logic is reviewable and can be re-applied; fact columns are hidden so reports use the measures |

---

## Data Validation

Beyond the checks in the quality gate, the loaded values were compared by hand with the sources when the model was built:

| Indicator | Checked against |
|---|---|
| Inflation, latest month | Statistics Iceland's consumer price index release |
| Key interest rate | The Monetary Policy Committee's latest statement |
| Unemployment rate | Statistics Iceland's PX-Web table for the Labour Force Survey |
| ISK/EUR and ISK/USD | The Central Bank's published daily rates (the Silver table holds the daily rates; Gold stores their monthly average) |
| Wage index | The month-on-month and annual changes in Statistics Iceland's release |
| GDP growth, last four quarters | Statistics Iceland's PX-Web table THJ01601 (year-on-year change, total GDP) |
| House price index, latest month | Statistics Iceland's PX-Web table VIS01106 (whole country) |

At the same time, the latest-value measures were reconciled with the Gold tables: a DAX query and a T-SQL query returned the same latest value for all eight indicators.

A manual check of Bronze found no unparseable dates and no empty values in the Central Bank, GDP or monthly Statistics Iceland data. Bronze holds every series in the three Central Bank groups it loads; Silver keeps the four the model uses.

---

## Limitations and Next Steps

- **No shrunken month dimension.** Month-level slicing uses `dim_date`; a `dim_month` would be the next modelling step.
- **Model security.** Access to the model relies on workspace roles; row-level security is not configured.
- **Silver check is basic.** The notebooks count rejected rows and missing source series, but the series names are listed both in the `MERGE` and in the check, rejected rows are counted and not stored (no quarantine), the check runs after the `MERGE`, every failure has the same severity, and the Spark transformations have no unit tests.
- **Fixed date range.** `dim_date` ends on 2030-12-31, so `02_load_procedures.sql` needs a new end date before then.

---

## Project Structure

```text
├── notebooks/                          # Lakehouse: Bronze in PySpark, Silver in Spark SQL
│   ├── bronze/                               # PySpark: schema setup and API ingestion, full or incremental
│   └── silver/                               # Spark SQL: CREATE TABLE IF NOT EXISTS + MERGE + quality check
├── pipeline/                           # Pipeline definition (JSON), IDs replaced by placeholders
├── warehouse/                          # Warehouse (T-SQL)
│   ├── 01_tables.sql                         # dim_date, two fact tables, dq_logs
│   ├── 02_load_procedures.sql                # MERGE procedure per table
│   ├── 03_validate_and_run.sql               # Quality gate and gold.load_gold
│   ├── 04_security.sql                       # Least-privilege roles
│   └── 05_monitoring.sql                     # Load history and failures
├── semantic_model/                     # TMDL scripts: measures, field parameter, relationships
├── report/                             # Power BI report theme
└── assets/                             # Screenshots
```

---

## Naming

Fabric items use a type prefix and snake_case; warehouse objects use medallion schemas and `dim_` / `fact_` tables.

| Item | Name |
|---|---|
| Lakehouse (Bronze, Silver) | `lh_iceland_economy` |
| Warehouse (Gold) | `wh_iceland_economy` |
| Notebooks | `nb_bronze_*`, `nb_silver_*` |
| Pipeline | `pl_load_iceland_economy` |
| Semantic model | `sm_iceland_economy` |
| Report | `rpt_iceland_economy` |

---

## How to Run

Requires a Fabric workspace on a trial or paid capacity.

1. Create a lakehouse `lh_iceland_economy` with **Lakehouse schemas** enabled. Import the six notebooks from `notebooks/` and set the lakehouse as each one's default.
2. In **Workspace settings → Data Engineering/Science → Spark settings → High concurrency**, turn on **For pipeline running multiple notebooks**.
3. Create the pipeline `pl_load_iceland_economy` with the six notebook activities as in [Pipeline](#pipeline), each with the session tag `iceland_economy`. Add a pipeline parameter `load_mode` (String, default `incremental`) and pass it to both Bronze activities as the base parameter `load_mode`. `nb_bronze_setup` creates the schemas and `silver.dq_logs`. Run it; the first run loads the full history because Bronze is empty.
4. Create a warehouse `wh_iceland_economy` in the same workspace and add the lakehouse in its Explorer. Run `warehouse/01`–`04`, then add the stored procedure activity `gold.load_gold` to the pipeline, after the three Silver notebooks. Add an Office 365 Email activity that runs when `gold.load_gold` fails or is skipped (it needs an Office 365 connection and your own recipient), then a Fail activity that runs when the email activity completes, and run the pipeline again.
5. Create a Direct Lake semantic model `sm_iceland_economy` on `dim_date`, `fact_economic_indicators_monthly` and `fact_gdp_quarterly`. In TMDL view, apply `semantic_model/relationships.tmdl` (the relationships are not detected from the warehouse keys), then `measures_1_base.tmdl`, `measures_2_derived.tmdl` and `field_parameter.tmdl`, in that order, and refresh the model. Mark `dim_date` as the date table and hide the fact columns. Build the report `rpt_iceland_economy` on it.
