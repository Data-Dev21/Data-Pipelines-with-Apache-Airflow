# Data Pipelines with Apache Airflow

Automated **ETL pipelines** for a music streaming company, Sparkify, built with **Apache Airflow** to orchestrate data workflows, ensure data quality, and enable easy backfills.

---

## 🎯 Project Overview

Sparkify wants to automate and monitor its data warehouse ETL pipelines. The goal of this project is to:

* Build **dynamic, reusable, and monitored ETL pipelines**
* Perform **data quality checks** after ETL to ensure accuracy
* Load JSON data from **S3** into a **Redshift data warehouse**
* Enable **easy backfills** for historical data

**Source data:**

* User activity logs (JSON)
* Song metadata (JSON)

---

## 🗂️ DAG Structure

The ETL pipeline consists of the following steps:

![Example DAG](Images/example-dag.png)

**Tasks:**

1. **begin_execution** – Creates DWH tables if they do not exist
2. **Stage_events** & **Stage_songs** – Load JSON data from S3 to Redshift using the Stage Operator
3. **Load_songplays_fact_table** – Loads data into the fact table using the Fact Operator
4. **Load_x_dim_table** – Loads dimension tables (artists, users, songs, time) using the Dimension Operator
5. **Run_data_quality_checks** – Validates data using the Data Quality Operator
6. **Stop_execution** – Marks the end of the DAG

---

## ⚙️ Operators

### Stage Operator

Loads JSON data from **S3 → Redshift**.

**Parameters:**

* `redshift_conn_id` – Redshift connection
* `aws_credentials_id` – AWS credentials connection
* `table` – Destination table
* `s3_bucket` – Source S3 bucket
* `s3_key` – Source S3 path
* `region` – AWS region
* `json` – JSON formatting option

**File:** `plugins/operators/stage_redshift.py`

---

### Fact Operator

Loads data from staging tables into the **songplays fact table**.

**Parameters:**

* `redshift_conn_id` – Redshift connection
* `sql_statement` – SQL insert statement for the fact table

**File:** `plugins/operators/load_fact.py`

---

### Dimension Operator

Loads data from staging tables into **dimension tables**.

**Parameters:**

* `redshift_conn_id` – Redshift connection
* `table` – Destination dimension table
* `sql_statement` – SQL query to insert data
* `truncate-insert` – Boolean flag to clear table before insert

**File:** `plugins/operators/load_dimension.py`

---

### Data Quality Operator

Runs **data validation tests** to ensure data accuracy.

**Parameters:**

* `redshift_conn_id` – Redshift connection
* `retries` – Number of retries before failing
* `tables` – Dictionary containing:

  * Key: Table name
  * Value: List containing:

    1. Columns with **NOT NULL** constraint to test
    2. Dictionary of **custom SQL queries** and expected results

**File:** `plugins/operators/data_quality.py`

---

## 📝 Requirements

* Apache Airflow ≥ 1.10.2
* Running **Amazon Redshift cluster**

---

## 🔧 Airflow Configuration

Configure AWS credentials and Redshift connections via Airflow UI:

1. Navigate to **Admin → Connections → Create**

2. **AWS Connection:**

   * Conn Id: `aws_credentials`
   * Conn Type: Amazon Web Services
   * Login: IAM Access Key ID
   * Password: IAM Secret Access Key

   ![AWS Connection](Images/connection-aws-credentials.png)

3. **Redshift Connection:**

   * Conn Id: `redshift`
   * Conn Type: Postgres
   * Host: Redshift endpoint (exclude port)
   * Schema: `dev`
   * Login: `awsuser`
   * Password: Redshift cluster password
   * Port: `5439`

   ![Redshift Connection](Images/connection-redshift.png)

---

## 🚀 Running the Pipeline

1. Upload project files to the **Udacity workspace**
2. Start Airflow using Bash:

```bash
/opt/airflow/start.sh
```

3. Wait for `Airflow web server is ready`
4. Open **Airflow UI** and turn the DAG **On**

![Start DAG](Images/Start-DAG.png)

---

## 📈 Data Quality

After ETL, the pipeline validates:

* Non-null columns in each table
* Custom SQL queries for data consistency
* Retries and exceptions for failing tests

---
