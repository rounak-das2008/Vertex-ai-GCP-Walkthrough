# Vertex AI GCP Walkthrough

This repository contains a step-by-step guide and accompanying code for a walkthrough of Google Cloud Platform's Vertex AI. The goal is to demonstrate how to leverage Vertex AI for various machine learning tasks, from data preparation to model deployment.

## 1. Introduction to Vertex AI

Vertex AI is a unified machine learning platform that allows you to build, deploy, and scale ML models faster. It brings together Google Cloud's ML offerings into a single environment for more efficient development workflows.

Key features of Vertex AI include:
*   **Managed Datasets:** Tools for managing and versioning your data.
*   **Notebooks:** Integrated Jupyter notebooks for interactive development.
*   **Training:** Scalable training infrastructure for custom models and AutoML.
*   **Model Registry:** Centralized repository for managing and versioning models.
*   **Endpoints:** Managed services for deploying models for online and batch predictions.
*   **Monitoring:** Tools for monitoring model performance and detecting drift.

## 2. Project Setup

Before you begin, ensure you have a Google Cloud Platform project set up and billing enabled.

### 2.1. Enable Necessary APIs

You'll need to enable the following APIs in your GCP project:

*   **Vertex AI API**
*   **Cloud Storage API**
*   **Cloud Build API** (if using custom containers for training)
*   **Artifact Registry API** (if using custom containers for training)

You can enable them via the GCP Console or using the `gcloud` CLI:

```bash
gcloud services enable \
    aiplatform.googleapis.com \
    cloudresourcemanager.googleapis.com \
    storage.googleapis.com \
    cloudbuild.googleapis.com \
    artifactregistry.googleapis.com
