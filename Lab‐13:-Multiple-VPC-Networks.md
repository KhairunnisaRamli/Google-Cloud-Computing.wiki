# Multiple VPC Networks

This page provides an overview of the Multiple VPC Networks lab. The lab explores Virtual Private Cloud (VPC) isolation parameters, custom network topologies, and advanced multi-homed routing behaviors within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Differentiated between auto mode networks with automatic regional allocations and custom mode VPC networks.
* Constructed custom mode VPC networks (`managementnet` and `privatenet`) with designated Classless Inter-Domain Routing (CIDR) blocks.
* Defined and applied ingress firewall rules to permit ICMP, SSH, and RDP communication across custom subnets.
* Analyzed cross-network connectivity to observe default isolation properties between internal private IP domains.
* Deployed a multi-homed VM instance (`vm-appliance`) carrying multiple network interface cards (NICs).
* Inspected kernel-level routing tables (`ip route`) to evaluate how default gateways impact multi-interface packet delivery.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Compute Engine (Virtual Machines)**
* **VPC Networks & Subnets (Custom Mode)**
* **Cloud Firewall (Ingress Rules)**
* **Google Cloud Shell & gcloud CLI**
* **Linux Networking Utilities (ifconfig, ip route)**

---

## Learning Outcomes

This lab provided practical experience with:

* Building and securing complex network topologies using Google Cloud's software-defined networking layer.
* Implementing hybrid infrastructure provisioning workflows using both the Cloud Console interface and the `gcloud` CLI.
* Testing boundary isolation rules to confirm that internal private IPs remain fully isolated across distinct VPC limits by default.
* Orchestrating multi-homed cloud appliances by binding separate network interfaces directly to multiple independent VPC environments.
* Identifying asymmetric routing limitations where all non-local outbound traffic automatically maps to the primary interface gateway unless policy-based routing rules are defined.
* Building a strong foundational dataset for architectural security design and multi-network corporate network perimeter management.