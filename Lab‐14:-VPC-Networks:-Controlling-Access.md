# VPC Networks: Controlling Access
An overview of deploying secure web servers on Google Cloud using VPC networks, network tags, and Identity and Access Management (IAM) role boundaries.

## Overview & Technologies
Instance Deployment: Provisioned blue (tagged web-server) and green (untagged) Nginx VMs.

Firewall Engineering: Configured an ingress rule (allow-http-web-server) for TCP port 80 and ICMP, scoped exclusively to the web-server tag.

IAM Audit: Evaluated the separation of duties between Network Admin and Security Admin roles using a dedicated service account.

Tech Stack: Google Cloud Platform (GCP), Compute Engine, VPC Networking, Cloud Firewall, IAM, Nginx.

 ### Technical Summary
1. Traffic Isolation & Network Tags
Connectivity tests from an isolated test-vm demonstrated how network tags restrict traffic perimeters:

Internal VPC Routing: curl requests to the internal private IPs of both servers succeeded due to the default, broad lateral communication rule (default-allow-internal).

External Perimeter Routing: A curl to the public IP of the tagged blue server succeeded, while requests to the untagged green server timed out, proving metadata tags successfully enforce granular public isolation.