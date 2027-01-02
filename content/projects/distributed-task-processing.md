---
title: "Distributed task processing platform"
description: "A multi-tenant ingestion and asynchronous processing system for UPI, IMPS and NEFT transaction data."
weight: 3
stack: "FastAPI · Celery · RabbitMQ · Redis · PostgreSQL · Docker · Kubernetes"
repo: "https://github.com/DiviyamPathak/distributed-task-queue"
tags: ["distributed-systems","backend","messaging","python"]
---

Developed a distributed task-processing platform for ingesting and reconciling UPI, IMPS and NEFT transaction data.

The system uses FastAPI for its API layer, Celery workers for asynchronous execution, RabbitMQ as the broker, Redis for supporting coordination, and PostgreSQL for persistent storage.

The implementation focuses on:

- Multi-tenant ingestion and schema normalization.
- Asynchronous processing and reconciliation workflows.
- Rate limiting and worker scaling.
- Containerized deployment and CI through GitHub Actions.

[View the source repository](https://github.com/DiviyamPathak/distributed-task-queue).
