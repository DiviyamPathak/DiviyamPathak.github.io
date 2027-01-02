---
title: "Serverless network latency tracker"
description: "A serverless endpoint monitor that records latency history and availability through AWS-managed services."
weight: 4
stack: "AWS Lambda · API Gateway · DynamoDB · CloudWatch · Terraform · GitHub Actions"
repo: "https://github.com/DiviyamPathak/network-conn-tracker"
tags: ["aws","serverless","terraform","observability"]
---

Built a serverless monitoring system for scheduled endpoint health and latency checks.

The architecture uses scheduled Lambda execution to probe registered public endpoints, stores timestamped measurements in DynamoDB, and exposes history through API Gateway. Terraform defines the infrastructure, while CloudWatch provides operational logs and monitoring.

The project includes URL validation to prevent registered targets from pointing at local or private network addresses, and uses on-demand DynamoDB billing to keep idle infrastructure costs low.

[View the source repository](https://github.com/DiviyamPathak/network-conn-tracker).
