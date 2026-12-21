# FastFood Big Data — Data Engineering & Analytics

## Overview

An academic Big Data engineering project focused on processing and analyzing simulated fast-food transactions using Apache Spark and a containerized data infrastructure.

The project explores batch processing, SQL analytics, graph processing and real-time data streaming through different components of the Big Data ecosystem.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python / PySpark | Data processing |
| Apache Spark | Distributed computing |
| Spark RDD | Batch processing |
| Spark SQL & DataFrames | Data transformation and analytics |
| Apache Kafka | Event streaming |
| Spark Streaming | Stream processing |
| GraphFrames | Graph-based data analysis |
| MinIO | Object storage |
| Apache Parquet | Columnar data storage |
| Docker & Docker Compose | Containerization and service orchestration |

## Project Objectives

- Process and analyze 50,000 simulated fast-food orders.
- Explore distributed batch processing using Spark RDDs.
- Perform structured data processing with Spark SQL and DataFrames.
- Calculate and validate business performance indicators.
- Explore graph analytics using GraphFrames.
- Explore real-time data processing using Apache Kafka and Spark.
- Store processed datasets in Parquet format.

## Project Architecture

```mermaid
flowchart TD
    A[Data Sources] --> B[Historical Order Data]
    A --> C[Data Producer]
    B --> D[Apache Spark]
    C --> E[Apache Kafka]
    E --> F[Stream Processing]
    D --> G[RDD Batch Processing]
    D --> H[Spark SQL and DataFrames]
    D --> I[GraphFrames]
    G --> J[Data Analytics]
    H --> J
    I --> K[Graph Analytics]
    H --> L[MinIO / Parquet]
```

## Project Structure

```text
bigdata-fastfood/
├── data/
│   └── restaurants.json
├── generator/
│   └── producer.py
├── src/
│   ├── part1_cluster_check.py
│   ├── part2_rdd_batch.py
│   ├── part3_sql_dataframes.py
│   ├── part4_graphframes.py
│   ├── part5_streaming_kafka.py
│   └── spark_utils.py
├── docker-compose.yml
├── Dockerfile.spark
├── .gitignore
└── README.md
```

## Processing Modules

### 1. Spark Cluster

Spark environment initialization and cluster connectivity verification.

### 2. RDD Batch Processing

Distributed processing of historical order data using Spark Resilient Distributed Datasets.

### 3. Spark SQL & DataFrames

Structured data transformations, analytical queries, aggregations and business KPI calculation.

### 4. Graph Analytics

Exploration of graph-based data processing using GraphFrames.

### 5. Stream Processing

Exploration of event-driven data processing using Apache Kafka and Spark.

## Getting Started

### Prerequisites

- Git
- Docker
- Docker Compose

### Clone the Repository

```bash
git clone https://github.com/Noha162/bigdata-fastfood.git
cd bigdata-fastfood
```

### Inspect Available Services

```bash
docker compose config --services
```

### Start the Environment

```bash
docker compose up -d
```

### Check Running Containers

```bash
docker compose ps
```

The processing modules are available in the `src/` directory, and the data producer is located in `generator/`.

### Stop the Environment

```bash
docker compose down
```

## Key Results

- Processing of 50,000 simulated orders.
- Data ingestion, transformation and aggregation using Apache Spark.
- Business KPI calculation, including total revenue and average order value.
- Consistent aggregation results across Spark processing approaches.
- Practical exploration of batch, graph and streaming technologies.

## Data Management

The project uses simulated transactional data. Generated datasets and temporary files are excluded from version control to keep the repository lightweight.

## Skills Developed

- Data Engineering
- Big Data Technologies
- Distributed Computing
- Batch and Stream Processing
- SQL and Data Analytics
- Data Transformation
- Graph Analytics
- Containerization

## Academic Context

Academic team project developed as part of the Digital Development and Information Systems engineering program at EMSI Rabat.

## Portfolio

**Noha Benmouna**

Final-year Computer Engineering Student — EMSI Rabat

- GitHub: https://github.com/Noha162
- LinkedIn: https://www.linkedin.com/in/noha-benmouna/

