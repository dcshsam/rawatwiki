---
type: entity
tags: [SAP AI, MLOps, BTP]
created: 2026-07-11
updated: 2026-07-11
---

# SAP AI Core

SAP BTP service that acts as the MLOps backbone for SAP's AI stack — deploys, runs, trains, and monitors both SAP-provided and custom AI/ML models and generative AI workflows.

## Role in the stack

- Hosts custom ML model training/inference pipelines alongside SAP-delivered models.
- Underpins the **Generative AI Hub** — model access, orchestration, prompt/grounding management for generative AI workflows.
- Paired with **SAP AI Launchpad** as the management console for monitoring deployments and scenarios.
- Execution backbone for **Joule Studio** — custom [[SAP Joule]] agents/skills run on AI Core underneath.

## Related

- [[SAP AI Structure]] — where AI Core sits in the overall stack
- [[SAP Joule]] — built on top of AI Core + Generative AI Hub
- [[SAP Business Data Cloud (BDC)]] — data foundation AI Core workloads draw on

## Source

- [[Blog - AI]]
