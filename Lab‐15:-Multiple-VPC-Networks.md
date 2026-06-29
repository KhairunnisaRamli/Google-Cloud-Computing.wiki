# Multiple VPC Networks

This page provides an overview of the Multiple VPC Networks technical lab. The lab explores Virtual Private Cloud (VPC) isolation parameters, custom network topologies, and advanced multi-homed routing behaviors within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Differentiated between auto mode networks with automatic regional subnets and custom mode VPC networks.
* Constructed custom mode VPC networks (`managementnet` and `privatenet`) using explicit Classless Inter-Domain Routing (CIDR) blocks.
* Defined and applied ingress firewall rules to permit ICMP, SSH, and RDP traffic across custom subnets.
* Analyzed cross-network connectivity to observe default isolation between internal private IP domains.
* Deployed a multi-homed VM instance (`vm-appliance`) configured with multiple Network Interface Cards (NICs).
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

## Summary

### 1. Custom Mode VPC and Firewall Topology

The deployment shifted away from standard auto mode configurations to build custom software-defined networks. The `managementnet` environment was provisioned via the Google Cloud Console, while `privatenet` was generated programmatically through the `gcloud` CLI. Within these networks, distinct subnets (`managementsubnet-1`, `privatesubnet-1`, and `privatesubnet-2`) were carved out with precise CIDR block allocations. Custom ingress firewall rules were mapped across both networks to permit administrative traffic over `tcp:22` (SSH), `tcp:3389` (RDP), and `icmp` from all source IPs (`0.0.0.0/0`).

### 2. Cross-Network Connectivity Analysis

To map out network boundaries, standalone compute instances (`managementnet-vm-1` and `privatenet-vm-1`) were deployed into their respective subnets. Testing connectivity from a baseline instance (`mynet-vm-1`) highlighted two core network behaviors:

* **External IP Mapping:** Ping operations to public external IP addresses succeeded across all VMs, confirming that public internet paths are governed strictly by individual firewall rule exceptions.
* **Internal Private Isolation:** Pings directed at internal private IPs succeeded only when the target resided within the exact same VPC network. Pings crossing VPC network boundaries failed completely, verifying that VPC networks operate as completely isolated routing domains by default.

### 3. Multi-Homed Routing Behaviors

To bridge these separate environments, a high-vCPU virtual appliance named `vm-appliance` was deployed using an `e2-standard-4` machine type to support multiple network interfaces. Three separate network interface cards (`nic0`, `nic1`, and `nic2`) were attached directly to `privatenet`, `managementnet`, and `mynetwork` respectively.

Running `sudo ifconfig` inside the appliance verified that it successfully pulled an internal IP identity from each connected subnet pool. However, network diagnostics exposed a major asymmetric routing limitation:

* **The Asymmetric Routing Caveat:** While the appliance seamlessly communicated with instances residing on its directly attached local subnets, traffic destined for remote subnets attached to secondary interfaces dropped.
* **Kernel Routing Verification:** Executing `ip route` within the appliance terminal revealed that the Linux kernel routing table automatically assigns a single default gateway route to the primary interface (`eth0`). Because secondary interfaces only inherit routes for their immediate local subnets, any traffic traveling to a non-local destination is forced out through `eth0`. If that traffic belongs to a different VPC network, it is dropped by the cloud network edge, demonstrating that policy-based routing tables must be manually built inside the OS to resolve multi-homed constraints.