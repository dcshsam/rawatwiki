---
type: concept
tags: [SAP AI, architecture]
created: 2026-07-11
updated: 2026-07-11
---

# SAP AI Structure

SAP's AI stack sits mostly on **SAP Business Technology Platform (BTP)** and spans several layers:

- **Foundation/infrastructure layer** — [[SAP AI Core]], the managed service for running, training, and orchestrating AI models.
- **Generative AI layer** — the Generative AI Hub (part of AI Core/AI Launchpad): governed access to foundation models from multiple providers, plus orchestration, prompt management, and grounding.
- **Embedded/application layer** — AI capabilities built directly into SAP applications (S/4HANA, SuccessFactors, Ariba, etc.).
- **Experience/copilot layer** — [[SAP Joule]], the conversational AI copilot layered across the application suite.
- **Data layer** — [[SAP Business Data Cloud (BDC)]], unifying SAP and non-SAP data as the foundation AI features draw on.

Governance runs through all layers — SAP's "relevant, reliable, responsible" AI framework and internal AI ethics/governance boards scope which models and use cases are approved.

## Related

- [[SAP AI Core]]
- [[SAP Joule]]
- [[SAP Business Data Cloud (BDC)]]
- [[SAP AI Enterprise Architecture]]

## Source

- [[Blog - AI]]
