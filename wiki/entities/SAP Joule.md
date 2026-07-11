---
type: entity
tags: [SAP AI, copilot, agentic AI]
created: 2026-07-11
updated: 2026-07-11
---

# SAP Joule

SAP's generative AI copilot, embedded natively across SAP applications (S/4HANA, SuccessFactors, Ariba, etc.) rather than delivered as a standalone chat window.

## Architecture

- Built on BTP, using the **Generative AI Hub** (on [[SAP AI Core]]) for model access and orchestration.
- **Grounds** responses against SAP's own business data/context — via [[SAP Business Data Cloud (BDC)]] and underlying application data — rather than answering from generic LLM knowledge alone.
- **Joule Studio** and the Joule Agent framework let customers/partners build custom agents and skills, using low-code tooling plus AI Core execution.
- Moving toward an **agentic** model: multi-step, multi-agent workflows that take actions across SAP modules, not just single-turn Q&A.
- Embedded UX — appears contextually inside SAP applications rather than as a separate product.

## Related

- [[SAP AI Core]] — execution backbone
- [[SAP Business Data Cloud (BDC)]] — grounding data source
- [[SAP AI Structure]] — where Joule sits as the experience/copilot layer
- [[SAP AI Enterprise Architecture]] — build-vs-consume decisions for Joule Studio vs. out-of-the-box Joule

## Source

- [[Blog - AI]]
