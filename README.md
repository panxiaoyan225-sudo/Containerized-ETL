# Containerized ETL

*Fragmented institutional data in. Validated, reusable datasets out.*

**Raw data is kept. Bad records are stopped. Running it twice creates no duplicates.**

An automated, containerized pipeline built around a Canadian higher-education use case. API ingestion, data-quality enforcement, historical snapshots, and relational persistence work together to support reliable institutional reporting and longitudinal analysis.

```mermaid
flowchart LR
    API["Hipo Labs API"] --> E["Extract<br/>retry + backoff"]
    E --> B["Bronze<br/>raw JSON snapshots"]
    B --> V["Validate<br/>schema + logic"]
    V -->|valid| S["Silver<br/>MySQL, upsert"]
    V -->|failed| L["Logged, not loaded"]
    S --> R["Reporting and analysis"]
    A["Airflow DAG<br/>daily"] -.-> E
```

<!-- Add proof: row counts after run 1 and after run 2 (they should match). -->

## How it works

- **Ingest.** Pulls nested JSON from the Hipo Labs API. Retry logic with exponential backoff handles network instability, and extraction is kept separate from transformation.
- **Validate.** Schema, structure, and logical checks (including required institutional attributes) run before anything reaches the final tables. Records that fail are rejected and logged.
- **Bronze and silver.** Bronze keeps the raw JSON snapshots, so data can be reprocessed without calling the API again. Silver holds validated relational data in MySQL, and SQLAlchemy upserts avoid duplicate records when ingestion repeats.
- **Orchestrate.** An Airflow DAG, `university_etl`, runs extract, transform, and load daily or on demand with LocalExecutor. Docker Compose runs the services: PostgreSQL holds the Airflow metadata and MySQL holds the institutional data.

## What each part solves

| Problem | What handles it |
|---|---|
| Fragmented sources | External institutional data consolidated into relational datasets |
| Manual data handling | Automated, recurring ingestion and transformation |
| Data-quality risk | Validation before persistence |
| Limited historical traceability | Raw snapshots kept in Bronze |
| Operational reliability | Orchestration, logging, and containerized services |

The result is a structured foundation for institutional reporting, performance monitoring, and longitudinal analysis.

## Run it

The project runs as a containerized local environment with Docker Compose. The Airflow web interface is at `http://localhost:8080`. The `university_etl` DAG runs daily and can also be triggered manually. See the Docker Compose configuration and the source files for service setup.

<details>
<summary><b>Pipeline components and technology stack</b></summary>

| Component | Responsibility |
|---|---|
| Python | API extraction and data transformation |
| Pandas | Structured data processing |
| SQLAlchemy | Database interaction and upsert operations |
| MySQL | Persistent institutional data |
| Apache Airflow | Scheduling and workflow orchestration |
| PostgreSQL | Airflow metadata storage |
| Docker and Docker Compose | Reproducible service environment |

**Stack:** Python 3.11, SQL, Pandas, MySQL, PostgreSQL, Apache Airflow, Docker, Docker Compose, SQLAlchemy, Medallion architecture (Bronze and Silver).

</details>

<details>
<summary><b>Full architecture diagram</b></summary>

```mermaid
flowchart TB
    A["External Data Source<br/>Hipo Labs API"] --> B["Extract<br/>Python · REST API · Retry Logic"]

    B --> C["BRONZE LAYER<br/>Raw JSON Snapshots<br/>Historical Preservation"]

    C --> D["Transform & Validate<br/>Pandas · Schema Checks<br/>Logical Consistency"]

    D -->|Validated records| E["SILVER LAYER<br/>MySQL Relational Tables<br/>SQLAlchemy · Upsert"]

    D -->|Validation failures| F["Logging & Error Tracking"]

    B --> G["Pipeline Monitoring<br/>Row Counts · API Latency"]
    D --> G
    E --> G

    H["Apache Airflow<br/>DAG Scheduling & Orchestration"] -.-> B
    H -.-> D
    H -.-> E

    I["Docker Compose<br/>Containerized Services"] -.-> H
    I -.-> E
    I -.-> J["PostgreSQL<br/>Airflow Metadata"]

    E --> K["Analytics & Reporting<br/>Institutional Performance Data"]
```

</details>

> Validation makes data trustworthy. Automation makes it repeatable. Architecture makes it reusable.  

 > Reliable intelligence begins with reliable data.
