# Managed Service for Apache Spark: Qwik Start - Console

This page provides an overview of the Managed Service for Apache Spark (Cloud Dataproc): Qwik Start - Console lab. The lab explores fully managed cluster deployment, cloud-scale data processing, and dynamic horizontal scaling within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Configured and authorized platform access control permissions for the default Compute Engine runtime identity.
* Deployed a multi-node Apache Spark cluster utilizing standardized compute series and custom disk parameters via the Cloud Console.
* Submitted an analytical Spark processing job to calculate mathematical constants using the Monte Carlo parallelization method.
* Evaluated job runtime execution streams to inspect output data logs.
* Executed a live cluster modification to dynamically increase worker node compute capacity without downtime.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Cloud Dataproc** (Managed Service for Apache Spark and Hadoop)
* **Compute Engine** (Manager and Worker Node Infrastructure)
* **Identity and Access Management (IAM)** (Service Account Entitlement Delegation)
* **Cloud Storage** (Storage Administrator Resource Bridging)
* **Apache Spark** (Distributed Data Processing Framework)

---

## Summary

### 1. Security Baseline and Identity Entitlement Delegation

Before initializing the analytics platform, the environment required explicit API activation and security adjustments to avoid runtime access violations. First, the Cloud Dataproc API was verified as enabled for the project. Next, permissions for the primary resource identity were adjusted through the IAM dashboard to ensure smooth data movement between the compute nodes and object storage buckets.

The following service account authorization update was applied:

* **Target Principal:** Compute Engine Default Service Account (`[project-number]-compute@developer.gserviceaccount.com`)
* **Assigned Role Assignment:** Storage Admin (`roles/storage.admin`)

This step granted the cluster's underlying virtual machines full read and write clearance over Cloud Storage resources, ensuring uninterrupted logging, resource bridging, and job state persistence.