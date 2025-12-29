# 🎧 Data Pipeline with Apache Airflow

Sparkify, a music streaming company, is enhancing its data infrastructure by introducing **automation, scheduling, and monitoring** for its data warehouse ETL pipelines. To achieve this, Sparkify has chosen **Apache Airflow** as the orchestration tool for managing and monitoring workflows.

This project focuses on building a **robust, scalable data pipeline** using Airflow to process and load data into a data warehouse efficiently.

---

## 🚀 Apache Airflow

[Apache Airflow](https://github.com/apache/airflow) is an open-source platform used to **programmatically author, schedule, and monitor workflows**. It allows data engineers to define workflows as code, making pipelines more maintainable, scalable, and observable.

Key benefits:

* Dynamic pipeline generation
* Built-in scheduling and monitoring
* Rich UI for tracking workflow execution
* Easy integration with cloud services

---

## 📊 Datasets

The data used in this project is stored in **Amazon S3** and provided in **JSON format**:

* **Log Data:**
  `s3://udacity-dend/log_data`
  Contains user activity logs from the Sparkify music streaming app.

* **Song Data:**
  `s3://udacity-dend/song_data`
  Contains metadata about songs and artists in the Sparkify music catalog.

---

## 🎯 Project Objective

* Design and implement **Airflow DAGs** to orchestrate ETL workflows
* Load raw JSON data from S3
* Transform and load data into a data warehouse
* Add **data quality checks** and monitoring
* Enable automation and observability of data pipelines

---