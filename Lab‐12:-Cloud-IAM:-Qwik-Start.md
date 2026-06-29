# Cloud IAM: Qwik Start

This page provides an overview of the Cloud IAM: Qwik Start foundational lab. The lab introduces Google Cloud Identity and Access Management (IAM), a core security framework that allows administrators to authorize who (identity) has what access (roles) to which resources within the Google Cloud Platform (GCP) ecosystem.

---

## Overview

The following tasks were completed during this lab:

* Explored the foundational concepts of Identity and Access Management (IAM), differentiating between primitive and predefined roles.
* Analyzed the operational boundaries of the Browser, Viewer, Editor, and Owner primitive roles.
* Deployed a secure Google Cloud Storage bucket using a primary administrative account to serve as an access control marker.
* Evaluated resource visibility and behavior from the perspective of a secondary restricted account under a project-level Viewer scope.
* Simulated an offboarding workflow by revoking project-level access entirely to observe security policy propagation and permission denial enforcement.
* Applied the principle of least privilege by assigning a granular, resource-specific role (Storage Object Viewer) to an explicit identity.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Identity and Access Management (IAM)**
* **Google Cloud Storage (GCS)**
* **Google Cloud Shell**
* **gcloud Command-Line Interface (CLI)**

---

## Learning Outcomes

This lab provided practical experience with:

* Coordinating multi-user configurations to audit and verify access control policies from different permission levels.
* Modifying centralized cloud access layers to dynamically grant, adjust, or strip user privileges.
* Understanding how primitive roles pass sweeping, project-wide visibility rights versus targeted resource-specific roles.
* Verifying real-time policy propagation and handling automated security access errors inside the cloud console.
* Building a strong technical understanding of how explicit IAM controls are structured to uphold a comprehensive zero-trust operational posture across cloud infrastructures.