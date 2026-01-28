# ETL DigitalCook PFE

## Overview
This project implements an ETL (Extract, Transform, Load) pipeline using **Apache Airflow**, **PostgreSQL**, and **MongoDB**. It is designed to aggregate and process recruitment-related data (candidates, companies, job offers, etc.) from various sources and load them into a Data Warehouse for analysis (e.g., via PowerBI).

## Architecture
The ETL process is orchestrated by Airflow and consists of two main layers in the DAGs:

1.  **Staging Area (`dags/Staging_area`)**:
    *   Scripts responsible for extracting raw data from sources (e.g., Wikipedia for country codes, external APIs, or direct MongoDB access) and preparing it.

2.  **Data Warehouse (`dags/DataWarehouse`)**:
    *   DAGs that handle the transformation logic and loading of data into the dimensional model (Star Schema).
    *   **Dimension Tables**: `DimCandidats`, `DimEntreprise`, `DimOffreEmploi`, etc.
    *   **Fact Table**: `fact_recrutement` (centralizes recruitment process events).
    *   **Master DAG (`Dag_Master.py`)**: Orchestrates the execution order of all other DAGs to ensure data integrity (dependencies between dimensions and facts).

## Prerequisites
*   **Docker Desktop** installed and running.
*   **Docker Compose**.

## Installation & Setup

1.  **Clone the repository**:
    ```bash
    git clone <repository_url>
    cd ETL_DigitalCook_PFE
    ```

2.  **Initialize Airflow**:
    The project uses the official Apache Airflow Docker image. The `docker-compose.yml` includes services for:
    *   Airflow Webserver, Scheduler, Worker, Triggerer
    *   PostgreSQL (Metadata DB)
    *   Redis (Celery Broker)

    Start the containers:
    ```bash
    docker-compose up -d
    ```
    *Note: The first run might take a few minutes to initialize the database and create the default user.*

3.  **Access Airflow UI**:
    *   Open your browser at [http://localhost:8080](http://localhost:8080).
    *   **Username**: `airflow`
    *   **Password**: `airflow`

## Usage

1.  **Connections**:
    Ensure the necessary connections are configured in Airflow (if not hardcoded or handled via env vars). The project relies on:
    *   `postgres`: Connection to the local Postgres Data Warehouse.
    *   `mongo_default`: Connection to the MongoDB source.

2.  **Triggering the Pipeline**:
    *   Go to the **DAGs** view in the Airflow UI.
    *   Look for `run_ETL_dag` (Dag_Master).
    *   Trigger this DAG manually to start the full ETL chain. It will sequentially trigger the dimension loaders and finally the fact table loader.

## Project Structure

```
ETL_DigitalCook_PFE/
├── dags/
│   ├── Staging_area/       # Extraction scripts
│   └── DataWarehouse/      # Loading Logic for Dimensions & Facts
│       ├── Dag_Master.py   # Main Orchestrator
│       └── ...
├── docker-compose.yml      # Docker services configuration
├── DockerFile              # Custom image definition (if used)
├── requirements.txt        # Python dependencies (pymongo, etc.)
└── .env                    # Environment variables
```
