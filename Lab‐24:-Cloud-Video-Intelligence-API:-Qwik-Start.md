# Cloud Video Intelligence API: Qwik Start

This page provides an overview of the Cloud Video Intelligence API: Qwik Start foundational lab. The lab demonstrates how to use pre-trained machine learning models to extract metadata, detect entities, and label objects within high-definition video files using asynchronous REST API workflows.

---

## Overview

The following tasks were completed during this lab:

* Created a dedicated IAM service account for secure, isolated API authorization.
* Generated and activated a local service account key file (`key.json`) to handle credential checking.
* Formulated an asynchronous data tracking payload request mapping a public Cloud Storage video resource (`train.mp4`).
* Dispatched an authenticated video annotation request to the Video Intelligence endpoint using `curl`.
* Polled the asynchronous job status endpoint to download and analyze the final metadata tracking telemetry.

---

## Technologies Used

* **Google Cloud Platform (GCP)**
* **Cloud Video Intelligence API** (Pre-trained Computer Vision and Video Analytics Engine)
* **Identity and Access Management (IAM)** (Service Account Token Generation)
* **cURL & JSON** (REST API Interfacing and Payload Assembly)

---

## Summary

### 1. Authorization Engineering and Access Token Minting

The workflow began by establishing a secure identity plane in Cloud Shell. To maintain strict access controls, a customized service account named `quickstart` was generated:

```bash
gcloud iam service-accounts create quickstart

```

Next, a private key file was linked to this service identity and used to authenticate the local Cloud Shell environment session:

```bash
gcloud iam service-accounts keys create key.json --iam-account quickstart@$PROJECT_ID.iam.gserviceaccount.com

gcloud auth activate-service-account --key-file key.json

```

By utilizing `gcloud auth print-access-token`, short-lived Bearer tokens were generated to handle secure handshakes with the external REST service plane.

### 2. Request Formatting and Ingestion

Because processing video files requires significant computational overhead, the Video Intelligence API runs jobs asynchronously rather than holding a network connection open. A payload tracking map named `request.json` was created to point to a public video asset and request label detection features:

```json
{
   "inputUri":"gs://spls/gsp154/video/train.mp4",
   "features": [
       "LABEL_DETECTION"
   ]
}

```

This tracking configuration was then dispatched directly to the API endpoint using a POST network call:

```bash
curl -s -H 'Content-Type: application/json' \
    -H 'Authorization: Bearer '$(gcloud auth print-access-token)'' \
    'https://videointelligence.googleapis.com/v1/videos:annotate' \
    -d @request.json

```

### 3. Asynchronous Operation Polling and Telemetry Parsing

The vision engine responded immediately with a tracking operation identifier token, confirming that the processing job had successfully queued:

```json
{
  "name": "projects/474887704060/locations/asia-east1/operations/16366331060670521152"
}

```

To monitor the progress of the analysis, a GET request was sent to the operations endpoint using the specific tracking ID returned by the previous step:

```bash
curl -s -H 'Content-Type: application/json' \
    -H 'Authorization: Bearer '$(gcloud auth print-access-token)'' \
    'https://videointelligence.googleapis.com/v1/projects/PROJECTS/locations/LOCATIONS/operations/OPERATION_NAME'

```

After the backend model finished processing, the polling response returned a `"done": true` status flag along with the final video analysis data.

The core structural metadata results captured include:

* **Entity Mapping:** The model successfully identified distinct visual features, mapping the train machine asset to the standard entity ID `/m/01yrx`.
* **Temporal Segment Tagging:** The engine recorded precise timeline offsets for each identified object, noting that the train entity appeared continuously from `0s` to `14.833664s`.
* **Model Confidence Metrics:** The neural network applied an accuracy ranking to its own prediction, recording a high confidence score of `0.98509187` (98.5% confidence) for the detected train label. This workflow shows how developers can easily orchestrate advanced computer vision analysis without building or training underlying infrastructure.