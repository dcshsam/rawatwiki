---
type: note
tags: [SAP AI, SAP Joule, SAP BDC, blog]
created: 2026-07-11
updated: 2026-07-11
---

# SAP AI — What I Know

Personal notes on SAP's AI stack: structure, core services, Joule, Business Data Cloud, and the enterprise architect's role. First draft — flag anything wrong or thin so it can be corrected.

Related people: [[Sameer]], [[Abhijeet]]

## 1. SAP AI Structure

SAP's AI stack sits mostly on **SAP Business Technology Platform (BTP)** and spans a few layers:

- **Foundation/infrastructure layer** — [[SAP AI Core]], the managed service for running, training, and orchestrating AI models (SAP-provided and custom).
- **Generative AI layer** — the **Generative AI Hub** (part of AI Core/AI Launchpad), which gives access to foundation models from multiple providers (SAP-hosted and hyperscaler-hosted) through a single, governed interface, plus orchestration, prompt management, and grounding.
- **Embedded/application layer** — AI capabilities built directly into SAP applications (S/4HANA, SuccessFactors, Ariba, etc.) — things like predictive scenarios, embedded ML, and increasingly generative features surfaced through [[SAP Joule]].
- **Experience/copilot layer** — [[SAP Joule]] itself, the conversational AI copilot layered across SAP's application suite.
- **Data layer** — [[SAP Business Data Cloud (BDC)]], which unifies SAP and non-SAP data (including a Databricks partnership) as the data foundation AI features increasingly draw on.

Governance threads through all of it: SAP's "relevant, reliable, responsible" AI framework, plus the AI ethics/governance boards that scope which models and use cases are approved.

## 2. Use of SAP AI Core

**SAP AI Core** is the MLOps backbone: a BTP service for deploying, running, and monitoring both SAP-built and custom AI/ML models and generative AI workflows, without the customer having to stand up their own ML infrastructure. Typical uses:

- Hosting and scaling custom ML models (training + inference pipelines) alongside SAP-delivered ones.
- Running generative AI workflows via the **Generative AI Hub** — model access, orchestration, prompt/grounding management — for building AI-powered extensions and side-by-side apps.
- Paired with **SAP AI Launchpad** as the management UI/console for monitoring deployments, scenarios, and configurations across AI Core instances.
- Backbone for **Joule Studio** — building and deploying custom Joule agents/skills relies on AI Core underneath.

## 3. SAP Joule Architecture

[[SAP Joule]] is SAP's generative AI copilot, embedded natively across SAP applications rather than being a separate chat window. Architecturally:

- Sits on top of BTP and the Generative AI Hub for model access and orchestration.
- Uses **grounding** against SAP's own business data and context (via SAP Business Data Cloud / underlying application data) so responses are tied to the customer's actual business objects, not just a generic LLM response.
- **Joule Studio** (and the broader Joule Agent framework) lets customers/partners build custom agents and skills that plug into Joule, using low-code tools plus AI Core for the underlying execution.
- Designed around an **agentic** model — moving from single-turn Q&A toward multi-step, multi-agent workflows that can take actions across SAP modules (not just answer questions).
- Embedded UX: appears contextually inside S/4HANA, SuccessFactors, Ariba, etc., rather than as a standalone product.

## 4. SAP BDC (Business Data Cloud) uses AI

[[SAP Business Data Cloud (BDC)]] is SAP's newer (2025-era) data platform play — a managed SaaS data layer that unifies SAP application data with external/non-SAP data, built in partnership with **Databricks**. AI ties in via:

- Acting as the trusted, governed data foundation that [[SAP Joule]] and other generative AI features ground their answers in — reducing hallucination risk by anchoring responses to real, current business data.
- Bringing SAP's semantically-rich business data (e.g. via CDS models) into a form usable by Databricks' AI/ML and data-science tooling, so customers can build custom models against SAP data without heavy ETL.
- Supporting pre-built AI-ready data products/insights ("data products") that combine SAP and third-party data for analytics and agent consumption.
- Enterprise architecture implication: BDC becomes the shared data substrate that both embedded (Joule) and custom (AI Core) AI initiatives are expected to draw from, rather than every AI project building its own pipeline.

## 5. SAP AI Enterprise Architects

The role for enterprise architects (EAs) working on SAP AI initiatives centers on a few things:

- **Reference architecture ownership** — deciding how AI Core, Generative AI Hub, Joule, and BDC fit together for a given landscape (which workloads are embedded/SAP-managed vs. custom-built).
- **Governance** — model selection, data grounding/privacy boundaries, responsible-AI policy enforcement, and integration with existing IAM/security architecture.
- **Build vs. consume decisions** — when to use out-of-the-box Joule capabilities vs. building custom agents/skills via Joule Studio + AI Core.
- **Data architecture alignment** — ensuring BDC (or equivalent data foundations) is positioned correctly so AI features have clean, governed, current data to ground against.
- **Change management** — since Joule and embedded AI features roll out continuously (SAP ships updates frequently), EAs need a process for evaluating and adopting new AI capabilities as they land, not just a one-time design.

---

*Notes on [[Sameer]] and [[Abhijeet]] — role/relationship to these initiatives to be added.*
