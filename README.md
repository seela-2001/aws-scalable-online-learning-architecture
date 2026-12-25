# Scalable Online Learning Platform – AWS Architecture

![AWS Architecture](architecture.png)

## Overview

This project presents a scalable and highly available AWS architecture for an online learning platform serving approximately **50,000 daily students**, with traffic increasing up to 4x during exams and live sessions.

The architecture addresses common cloud engineering challenges, including traffic spikes, database bottlenecks, video delivery performance, reliable answer submissions, and asynchronous notifications.

**Project Type:** AWS Architecture Design Case Study  
**Cloud Provider:** Amazon Web Services (AWS)

## Business Requirements

- Support high traffic during exams and live sessions.
- Maintain availability during Availability Zone failures.
- Improve video streaming and content delivery performance.
- Reduce database load during peak traffic.
- Ensure student answers are not lost or duplicated.
- Process notifications asynchronously.
- Support automated backups and recovery.

## Architecture Components

### 1. Application Layer – High Availability

- **Amazon EC2:** Hosts the application servers.
- **Application Load Balancer (ALB):** Distributes incoming traffic across healthy application instances.
- **EC2 Auto Scaling Group:** Automatically adjusts application capacity based on demand.
- **Multi-AZ Deployment:** Runs application instances across multiple Availability Zones.

### 2. Video Delivery and Storage

- **Amazon S3:** Stores video files and static assets.
- **Amazon CloudFront:** Delivers cached content with lower latency and reduces repeated requests to the origin.

### 3. Database Layer

- **Amazon RDS PostgreSQL:** Stores student accounts, exams, questions, and answers.
- **Multi-AZ Deployment:** Provides database high availability and automatic failover.
- **Read Replicas:** Distribute read-heavy workloads and reduce pressure on the primary database.
- **Amazon ElastiCache (Redis):** Caches frequently accessed data, such as exam questions, to reduce database reads.

### 4. Asynchronous Processing

- **Amazon SNS:** Publishes events to subscribers.
- **Amazon SQS:** Buffers messages and decouples application requests from background processing.
- **AWS Lambda / Background Workers:** Processes notifications and other background tasks.

This approach prevents notification processing from slowing down the main application workflow.

### 5. Data Reliability and Idempotency

Student answer submissions require strong data consistency and reliability.

The design uses:

- PostgreSQL as the primary source of truth.
- Database transactions to save answers and their idempotency records atomically.
- Unique constraints to prevent duplicate operations.
- Idempotency keys to distinguish retries from new user actions.

**Duplicate Request:** Reusing the same idempotency key returns the previous operation's result without executing it again.

**New User Action:** Changing an answer creates a new operation with a new idempotency key, while updating the current answer.

For additional auditability, previous answer versions can be stored separately.

### 6. Backup and Disaster Recovery

- Automated RDS backups.
- Point-in-Time Recovery (PITR).
- Amazon S3 for backup storage and archived content.

## Key Request Flows

**Content Access:**

Student → CloudFront → S3

**Application Requests:**

Student → Route 53 → ALB → EC2 Application

**Answer Submission:**

Student → Application → PostgreSQL Transaction → Success Response

**Notifications:**

Application → SNS → SQS → Background Worker / Lambda

## Failure Scenarios and Handling

| Scenario | Proposed Solution |
|---|---|
| Availability Zone failure | ALB routes traffic to healthy instances in other AZs; Auto Scaling restores capacity. |
| RDS primary failure | RDS Multi-AZ automatic failover. |
| Database read pressure | Redis caching and Read Replicas. |
| Traffic spikes | EC2 Auto Scaling and CloudFront caching. |
| Duplicate answer submission | Idempotency keys and database constraints. |
| Worker failure | SQS retries and Dead-Letter Queue (DLQ). |
| Accidental data loss | Automated backups and Point-in-Time Recovery. |

## Key Architecture Decisions

| Challenge | AWS Service / Design |
|---|---|
| High Availability | Multi-AZ + ALB + Auto Scaling |
| Video Performance | S3 + CloudFront |
| Database Read Scaling | Redis + RDS Read Replicas |
| Database Failover | RDS Multi-AZ |
| Background Processing | SNS + SQS + Lambda |
| Data Consistency | PostgreSQL Transactions |
| Duplicate Prevention | Idempotency Keys + Unique Constraints |

## Key Concepts Demonstrated

- AWS Cloud Architecture
- High Availability and Fault Tolerance
- Horizontal Scaling
- Database Design and Optimization
- Caching Strategies
- Asynchronous Processing
- Idempotency and Data Consistency
- Disaster Recovery

## Project Scope

This repository documents an architecture design case study and its technical decisions. It is not a production deployment.

The objective is to demonstrate cloud architecture thinking, service selection, scalability considerations, and handling real-world failure scenarios.
