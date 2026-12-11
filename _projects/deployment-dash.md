---
name: Deployment Dash Intelligence
weight: 2
tools: [Kubernetes, YAML, Python, FastAPI, React, TypeScript, Docker, GitHub Actions, SARIF, Kubescape]
description: Read-only Kubernetes manifest analysis that explains deployment and container-security risks before release.
repo: https://github.com/sunkaradp/deployment-dash-intelligence
demo: https://sunkaradp.github.io/deployment-dash-intelligence/
image: /assets/images/projects/deployment-dash.webp
video: /assets/images/projects/deploydash-demo.mp4
video_poster: /assets/images/projects/deploydash-demo-poster.jpg
preview_label: MANIFEST REVIEW
preview: "Kubernetes YAML|Policy checks|Risk findings"
preview_note: "TypeScript · Docker API build · GitHub Actions · SARIF"
---
<video src="{{ '/assets/images/projects/deploydash-demo.mp4' | relative_url }}" poster="{{ '/assets/images/projects/deploydash-demo-poster.jpg' | relative_url }}" controls playsinline preload="metadata" style="display:block;width:100%;max-width:480px;margin:0 auto 28px;border-radius:8px;background:#0d1410"></video>

Deployment Dash analyzes Kubernetes manifests before release and reports explainable findings with severity, evidence paths and remediation guidance.

The browser performs deterministic checks locally; an optional FastAPI endpoint provides API-backed analysis. It can also import Kubescape SARIF reports from a GitHub Actions scan. It does not connect to or modify a live cluster.
