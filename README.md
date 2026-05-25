# AWS Serverless Contact Form Backend (End-to-End Integration)

This repository contains a fully decoupled, production-ready serverless backend architecture built on AWS. It automatically processes, validates, and stores user submissions from a live web entry point without managing any virtual servers.

---

## 🏗️ Architecture Overview

The project successfully integrates three core AWS services to achieve a high-performance, cost-effective serverless system:

1. **Amazon API Gateway (HTTP API):** Acts as the public entry point, exposing a live HTTP endpoint to receive incoming requests from client applications.
2. **AWS Lambda (Python):** Contains the core business logic. It triggers automatically on API requests, parses the data payload, and manages database interaction.
3. **Amazon DynamoDB:** A fully managed NoSQL database acting as the safe, highly persistent storage tier for user contact logs.

---

## 🛠️ Tech Stack & Services Used

* **Cloud Provider:** Amazon Web Services (AWS)
* **Compute:** AWS Lambda (Serverless Python Runtime)
* **API Management:** Amazon API Gateway
* **Database:** Amazon DynamoDB (NoSQL)
* **Infrastructure Strategy:** Serverless Architecture (Zero-Idle Costs)

---

## 🚀 How It Works & Implementation Steps

### 1. Database Provisioning
* Created a DynamoDB table named `company-contacts` with `email` configured as the Primary Partition Key.

### 2. Compute Logic Deployment
* Authored an asynchronous AWS Lambda function using Python and the `boto3` SDK to handle entry injection into DynamoDB.
* Configured execution roles (IAM) allowing safe writing privileges into the database.

### 3. API Integration
* Bound an open HTTP API Gateway trigger directly to the Lambda backend.
* Generated a secure, live execution URL capable of receiving external webhooks.

---

## 📊 Live Verification Results

* **API Execution Response:**
  ```json
  {
    "statusCode": 200,
    "body": "Data Saved Successfully!"
  }
