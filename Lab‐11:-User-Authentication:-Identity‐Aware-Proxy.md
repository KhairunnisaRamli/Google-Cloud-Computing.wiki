# User Authentication: Identity-Aware Proxy

This page provides an overview of the User Authentication: Identity-Aware Proxy lab. The lab introduces Identity-Aware Proxy (IAP), a Google Cloud service that intercepts web requests sent to an application, authenticates users via the Google Identity Service, and drops unauthorized traffic before it reaches the backend infrastructure.

---

## Overview

The following tasks were completed during this lab:

* Explored how Identity-Aware Proxy manages user authentication at the cloud network edge without requiring application code changes.
* Packaged and deployed a stateless Python Flask web service using the serverless Cloud Run environment.
* Toggled IAP perimeters on and off to observe operational changes for authenticated endpoints.
* Leveraged Identity and Access Management (IAM) permissions to assign the IAP-Secured Web App User role to explicit principals.
* Inspected incoming HTTP identity headers, including user emails and persistent unique identifiers.
* Extracted and cryptographically decoded the JWT assertion token using Google's public keys to verify data integrity.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Identity-Aware Proxy (IAP)**
* **Cloud Run (Serverless Container Platform)**
* **Google Cloud Shell & gcloud CLI**
* **Python, Flask, & PyJWT Library**
* **Identity and Access Management (IAM)**
* **JSON Web Tokens (JWT)**

---

## Learning Outcomes

This lab provided practical experience with:

* Shifting user authentication mechanics from the application codebase up into the managed cloud infrastructure layer.
* Securing serverless web resources against unauthenticated public access using network-edge perimeters.
* Implementing fallback security controls to detect header spoofing vulnerabilities through automated validation.
* Utilizing cryptographic signature validation to verify encrypted assertion tokens against Google's public signing keys.
* Building a strong technical foundation for zero-trust architectures using robust, multi-layered identity verification patterns.