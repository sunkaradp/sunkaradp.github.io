---
name: Oncall Guard
weight: 4
tools: [AWS, Amazon Bedrock AgentCore, Lambda, IAM, CloudWatch, Python, MCP]
description: Read-only on-call investigation agent with tool-level guardrails and human approval before a rollback can be proposed for execution.
repo: https://github.com/sunkaradp/oncall-guard
preview_label: GUARDED INCIDENT RESPONSE
preview: "CloudWatch alarm|Read-only investigation|Human approval"
preview_note: "AWS · AgentCore · IAM · MCP"
---
Oncall Guard is an AWS Bedrock AgentCore prototype that investigates CloudWatch alarms by reading scoped metrics and logs, then writes an incident summary.

Its central engineering focus is enforceable boundaries: the tool server is read-only, scope checks are applied at more than one layer, untrusted log content is treated as data, and a rollback requires a human approval step. The repository includes adversarial tests and a documented live security-control test result (37/37). The live test result applies to the documented test suite and is not a claim of independent security certification.
