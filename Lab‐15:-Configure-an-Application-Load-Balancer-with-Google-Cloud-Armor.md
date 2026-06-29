# Configure an Application Load Balancer with Google Cloud Armor

This page provides an overview of the Configure an Application Load Balancer with Google Cloud Armor advanced networking lab. The lab explores traffic optimization, multi-regional high availability, and edge-level security infrastructure within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Architected cross-regional failover perimeters using Compute Engine Managed Instance Groups (MIGs).
* Deployed and configured a Global External Application Load Balancer handling dual-stack client entry points.
* Defined custom health check boundaries (`http-health-check`) and upstream firewall mapping arrays.
* Executed concurrency stress tests via the `siege` benchmarking utility to observe automated multi-regional traffic overflow mechanics.
* Implemented Layer 7 edge-level security filtering using Google Cloud Armor security policies.
* Audited Cloud Armor security logs via Cloud Logging to inspect telemetry data for dropped packets.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Global External Application Load Balancer** (HTTP Layer 7 Proxying)
* **Google Cloud Armor** (Edge WAF & IP Enforcement Security)
* **Compute Engine: Managed Instance Groups (MIGs)** (Auto-scaling Compute Infrastructure)
* **Cloud Firewall** (Health Check & Ingress Protocol Scoping)
* **Cloud Logging** (Security Event Telemetry Auditing)
* **Siege Utility** (Open-source HTTP Load Testing and Benchmarking)

---

## Summary

### 1. Baseline Network Layout and Managed Compute Layer

The architecture required configuring proper firewall rules on the default network before building the compute systems. First, `default-allow-http` was created to expose port 80 to internet traffic. Second, `default-allow-health-check` was implemented to permit inbound polling metrics from Google's native health-checking infrastructure blocks: `130.211.0.0/22` and `35.191.0.0/16`.

Next, two global instance templates were established, configured with metadata startup hooks pointing to an external initialization script (`startup.sh`). This script handles the automated deployment of Apache web services on boot. Using these templates, two separate regional Managed Instance Groups (MIGs) were deployed:

* **Region 1 Backend:** `Region 1-mig` (Configured to scale between 1 and 2 instances based on an 80% target CPU utilization signal).
* **Region 2 Backend:** `Region 2-mig` (Mirrored auto-scaling configuration deployed into a distinct secondary zone).