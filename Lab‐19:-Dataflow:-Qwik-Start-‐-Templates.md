# Dataflow: Qwik Start - Templates

This page provides an overview of the Dataflow: Qwik Start - Templates lab. The lab demonstrates how to orchestrate a serverless, real-time streaming data pipeline using Google-provided Dataflow templates to ingest live JSON event streams from a public Cloud Pub/Sub topic and route them directly into a structured BigQuery data warehouse table.

---

## Overview

The following tasks were completed during this lab:

* Reset and cycled the Cloud Dataflow service API to ensure clean streaming pipeline registration.
* Provisioned a target BigQuery dataset and a schema-defined, time-partitioned destination table.
* Created a Cloud Storage bucket to act as the pipeline's temporary execution staging workspace.
* Launched a serverless, distributed streaming data pipeline using the Pub/Sub to BigQuery Dataflow template.
* Executed SQL validation queries in the BigQuery console to audit and verify incoming live data streams.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Cloud Dataflow** (Serverless Stream & Batch Data Processing via Apache Beam)
* **Cloud Pub/Sub** (Enterprise Event Ingestion Service)
* **BigQuery** (Serverless, Cloud Data Warehouse)
* **Cloud Storage (GCS)** (Staging Object Storage File System)

---

## Summary

### 1. API Initialization and Environment Setup

The workflow began by cycling the central streaming engine API to avoid runtime deployment conflicts. Using Cloud Shell, the Dataflow API wrapper was forcefully disabled and re-enabled for the project environment:

```bash
gcloud services disable dataflow.googleapis.com --project $PROJECT_ID --force
gcloud services enable dataflow.googleapis.com --project $PROJECT_ID

```

### 2. BigQuery Data Warehouse Partitioning and GCS Prep

Next, the storage architecture required to capture incoming event records was built. A dataset named `taxirides` was created, followed by a schema-defined destination table named `realtime` using the `bq` command-line utility. To optimize analytical performance and reduce query scanning overhead, ingestion-time partitioning was applied to the timestamp field:

```bash
bq mk \
--time_partitioning_field timestamp \
--schema ride_id:string,point_idx:integer,latitude:float,longitude:float,\
timestamp:timestamp,meter_reading:float,meter_increment:float,ride_status:string,\
passenger_count:integer -t taxirides.realtime

```

Finally, a globally unique Cloud Storage staging bucket named after the Project ID was initialized using the `gsutil mb` utility to host the temporary execution binaries and staging files generated during the pipeline runtime.