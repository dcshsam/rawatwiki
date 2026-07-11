---
type: entity
tags: [SAP AI, SAP BDC, data platform, Databricks]
created: 2026-07-11
updated: 2026-07-11
---

# SAP Business Data Cloud (BDC)

SAP's managed SaaS data platform (2025-era) that unifies SAP application data with external/non-SAP data, built in partnership with **Databricks**.

## AI connection

- Acts as the trusted, governed data foundation [[SAP Joule]] and other generative AI features ground their answers in — anchoring responses to real, current business data to reduce hallucination risk.
- Exposes SAP's semantically-rich business data (e.g. via CDS models) in a form Databricks' AI/ML and data-science tooling can use directly, without heavy custom ETL.
- Supports pre-built AI-ready "data products" combining SAP and third-party data for analytics and agent consumption.
- Becoming the shared data substrate that both embedded ([[SAP Joule]]) and custom ([[SAP AI Core]]) AI initiatives are expected to draw from, rather than each project building its own pipeline.

## Related

- [[SAP Joule]] — primary consumer of BDC as a grounding source
- [[SAP AI Core]] — custom AI workloads also draw on BDC
- [[SAP AI Enterprise Architecture]] — data architecture alignment is a core EA responsibility here

## Source

- [[Blog - AI]]
