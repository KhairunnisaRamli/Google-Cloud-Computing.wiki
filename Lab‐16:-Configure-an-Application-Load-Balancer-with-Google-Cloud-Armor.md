# Configure an Application Load Balancer with Google Cloud Armor

This page provides an overview of the Configure an Application Load Balancer with Google Cloud Armor advanced architectural lab. The lab explores traffic optimization, multi-regional high availability, and edge-level security infrastructure within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Architected cross-regional failover perimeters using Compute Engine Managed Instance Groups (MIGs).
* Deployed and configured a Global External Application Load Balancer handling dual-stack (IPv4 and IPv6) client entry points.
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

The architecture required configuring proper firewall rules on the default network before building the compute infrastructure. First, `default-allow-http` was created to expose port 80 to internet traffic for instances matching the `http-server` tag. Second, `default-allow-health-check` was implemented to permit inbound polling metrics from Google's native health-checking infrastructure blocks: `130.211.0.0/22` and `35.191.0.0/16`.

Next, global instance templates were established with metadata startup hooks pointing to an external initialization script (`startup.sh`) that automates Apache web service deployment on boot. Using these templates, two separate regional Managed Instance Groups (MIGs) were deployed:

* **Region 1 Backend:** `Region 1-mig` (Configured to scale between 1 and 2 instances based on an 80% target CPU utilization signal with a 45-second initialization window).
* **Region 2 Backend:** `Region 2-mig` (Mirrored auto-scaling configuration deployed into a distinct secondary zone).

### 2. Global Load Balancing Assembly

With the compute layer ready, a Global External Application Load Balancer named `http-lb` was deployed. Both IPv4 and auto-allocated IPv6 frontends were attached to the same port 80 ingress configuration.

The backend service architecture was defined with strict capacity rules to manage incoming traffic:

* **Region 1 Backend Service Group:** Configured with a rate-based balancing mode (`Rate`) targeting a maximum of 50 Requests Per Second (RPS) per instance at 100% capacity.
* **Region 2 Backend Service Group:** Configured with a resource utilization balancing mode (`Utilization`) targeting an 80% maximum backend utilization threshold at 100% capacity.

A custom health check (`http-health-check`) was created to poll endpoints over TCP port 80 every 5 seconds to ensure real-time health updates.

### 3. Concurrency Stress Testing and Regional Overflow Performance

To validate how the load balancer handles traffic distribution, a performance testing instance named `siege-vm` was launched in an independent location (`Region 3`). Because `Region 3` sits geographically closer to `Region 1`, standard single-user requests naturally routed directly to the `Region 1-mig` group. High-concurrency performance benchmarks can then be executed to study how traffic overflows to the secondary region when capacity thresholds are breached.