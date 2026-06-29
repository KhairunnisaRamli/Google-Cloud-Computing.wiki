# Managed Service for Apache Spark: Qwik Start - Command Line

This page provides an overview of the Managed Service for Apache Spark (Cloud Dataproc): Qwik Start - Command Line lab. The lab focuses on programmatic cluster administration, IAM boundary enforcement, and flexible resource scaling using the `gcloud` CLI within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Managed the Cloud Dataproc service dependency status programmatically using the `gcloud` CLI.
* Authorized granular identity bindings (`Storage Admin` and `Dataproc Worker`) on the default Compute Engine service account.
* Configured isolated subnet properties to enforce Private Google Access for secure API communication.
* Provisioned a high-performance, multi-node Apache Spark cluster entirely via command-line arguments.
* Submitted and analyzed a distributed Spark job to compute mathematical constants using parallelized tasks.
* Executed live horizontal cluster scaling commands to adjust active worker node allocations on demand.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Google Cloud SDK / gcloud CLI** (Programmatic Infrastructure Control)
* **Cloud Dataproc** (Managed Service for Apache Spark and Hadoop Frameworks)
* **Identity and Access Management (IAM)** (Role Binding Enforcements)
* **VPC Networking** (Private Google Access Configuration)
* **Apache Spark** (Distributed Cluster-Computing Engine)

---

## Summary

### 1. API Cycling, Network Isolation, and Identity Hardening

The workflow began with foundational environment preparation executed entirely within Google Cloud Shell. To ensure clean state propagation, the primary service engine was cycled by disabling and re-enabling the Cloud Dataproc API using the `--force` flag:

```bash
gcloud services disable dataproc.googleapis.com --force
gcloud services enable dataproc.googleapis.com

```

Because Dataproc utilizes the default Compute Engine service account to build underlying staging buckets, IAM policy bindings were applied to grant this runtime identity the exact permissions required to pass data securely across cloud layers:

* **Storage Admin (`roles/storage.admin`):** Granted full control over cluster-associated object storage buckets.
* **Dataproc Worker (`roles/dataproc.worker`):** Authorized worker nodes to register properly with the master coordinator node.

To ensure secure node-to-API communication, the network topology was updated by enabling Private Google Access on the default subnetwork. This networking parameter permits virtual machine instances lacking public external IP identities to communicate securely with Google APIs and services over internal cloud routing backplanes.