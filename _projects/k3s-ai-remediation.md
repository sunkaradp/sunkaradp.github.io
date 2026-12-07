---
image: /assets/images/projects/k3s-ai-remediation.webp
name: Kubernetes AI Remediation
weight: 2
tools: [Python, FastAPI, Docker, GHCR, Kubernetes, RBAC, Kustomize, Terraform, GitHub Actions, Trivy, Prometheus, Loki]
description: A constrained remediation service built around allowlisted runbooks, policy gates and safe defaults.
repo: https://github.com/sunkaradp/k3s-ai-remediation
demo: https://sunkaradp.github.io/k3s-ai-remediation-demo/
preview_label: POLICY-GATED REMEDIATION
preview: "Alert context|Policy gate|Allowlisted runbook"
preview_note: "Docker · GHCR · Terraform · Kustomize · Trivy · Prometheus"
---
A remediation service designed around a clear security boundary: the model can select from predefined runbooks, but cannot invent arbitrary commands to execute in a cluster.

The project includes OBSERVE, APPROVAL and AUTO policy modes, scoped RBAC, dry-run defaults, fallback diagnosis and a small set of predefined runbooks. The service and policy layer are implemented. End-to-end cluster deployment, live approval integration and chaos-test evidence remain tracked work, so this is presented as an engineering prototype rather than a production remediation system.
