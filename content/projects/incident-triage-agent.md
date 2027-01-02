---
title: "LLM-driven incident triage agent"
description: "An MCP-based workflow that connects an LLM to ServiceNow incident history and CMDB resources for incident classification and assignment recommendations."
weight: 2
stack: "Python · FastMCP · ServiceNow · Prometheus"
tags: ["automation","llm","servicenow","operations"]
---

Built an email-triggered incident triage agent using the Model Context Protocol (MCP). It exposes ServiceNow incident history and configuration-management data to an LLM through narrowly scoped tools.

The workflow supports:

- Retrieving relevant incident history and CMDB context.
- Recommending assignment groups and classifying incident priority.
- Using least-privilege ServiceNow API access.
- Evaluating recommendations against historical incidents.

In the project evaluation, the system achieved 85% assignment accuracy, reduced triage time by 35%, and kept end-to-end latency below two seconds.
