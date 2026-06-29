# Alteryx Designer Cloud: Qwik Start

This page provides an overview of the Alteryx Designer Cloud (formerly Cloud Dataprep by Trifacta): Qwik Start lab. The lab demonstrates how to visually explore, clean, and transform complex unstructured datasets using an intelligent, serverless data-preparation workspace within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Provisioned an independent Cloud Storage bucket to act as an execution storage backend.
* Initialized the Alteryx Designer Cloud / Dataprep service account identity and workspace parameters.
* Constructed a collaborative data processing Flow workspace to manage FEC metadata assets.
* Designed a text transformation recipe to fix mismatched schema definitions, standardize string records, and filter data distributions.
* Executed a primary relational join to blend disparate staging tables using inferred structural key signatures.
* Compiled complex analytical pivot and rounding operations to generate formatted summaries of campaign contributions.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Alteryx Designer Cloud / Cloud Dataprep** (Serverless Clicks-not-Code Data Wrangling Service)
* **Cloud Storage (GCS)** (Data Ingestion and Temp File Storage Backend)
* **Cloud Shell / gcloud CLI** (Programmatic Service Identity Provisioning)
* **Wrangle Language** (Declarative Data Transformation Scripting Syntax)

---

## Summary

### 1. Storage Configuration and Identity Initialization

The workflow began by setting up the necessary file repositories and access rights. A globally unique Cloud Storage staging bucket was created to host the raw target data files. Because Dataprep handles backend computational tasks using automated cloud assets, a command was executed in Cloud Shell to authorize its service account identity:

```bash
gcloud beta services identity create --service=dataprep.googleapis.com

```

This command successfully registered Dataprep's service identity within the project environment, opening secure data transmission paths between the Cloud Storage object layers and the visual transformation workspace.

### 2. Workspace Construction and Dataset Ingestion

Next, the visual data interface was launched and a development workspace called `FEC-2016` (United States Federal Elections Commission 2016) was established. The workspace was linked to an external public cloud directory (`gs://spls/gsp105/us-fec/`) to import two high-volume data structures:

* **`cn-2016.txt`:** Imported as *Candidate Master 2016* (Containing structural candidate baseline profiles).
* **`itcont-2016-orig.txt`:** Imported as *Campaign Contributions 2016* (Containing transactional financial contribution records).

### 3. Visual Recipe Engineering and Schema Formatting

The *Candidate Master 2016* data grid was initialized to filter records and correct structural format anomalies:

* **Temporal Slicing:** Selecting the peak data bin in `column5` automatically appended a date-bound filtering statement to keep only 2016 election cycle rows.
* **Type-Cast Corrections:** The interface flagged a data mismatch under `column6` because it was auto-assigned a strict US State geographic type while containing broad national identifiers like "US". This validation warning was cleared by overriding and down-casting the field metadata rule to a generic String.
* **Categorical Filtering:** The categorical representation bin value `P` under `column7` was selected to isolate presidential election entries and filter out other congressional candidate records.