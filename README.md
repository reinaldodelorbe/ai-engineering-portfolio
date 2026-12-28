# Reinaldo del Orbe | AI Engineering Portfolio

AI agent engineering · Local-first AI · Intelligent automation · Software engineering

I am an applied generative AI engineer in training, developing practical agent systems and engineering infrastructure through ATLABOS. My focus is on combining deterministic software, local AI models, structured workflows and explicit verification to build useful, maintainable systems.

## Featured projects

### [NEXO — Local-First AI Gateway](nexo/)

A local engineering gateway that routes requests to deterministic tools, specialist engines and local models through MCP, CLI and Python interfaces.

![NEXO technical evidence dashboard](nexo/media/technical-evidence.png)

**84 callable capabilities · 104 selectable resources · 115 passing gateway regression tests**

*Figures are recorded at the December 27, 2026 engineering milestone; see the project case study for definitions, test scope and remaining limitations.*

- [Engineering case study and architecture](nexo/)
- [Technical evidence and validation boundaries](nexo/technical-evidence.md)

### [Invoice Extraction & Validation Engine](invoice-engine/)

A local document-engineering pipeline for invoice field and line-item extraction, page-aware OCR, exact decimal validation, human review and structured exports.

![Invoice extraction engineering evidence](invoice-engine/media/technical-evidence.png)

**97.2% main fields · 98.6% line-number F1 · 0.9 s median document latency**

*Recorded on the V2.1 PDF route at the December 26, 2026 milestone: 48 synthetic documents, including 10 scans. These are not customer accuracy or production performance claims. Later versions and their separate quality-gate results are documented below.*

- [Engineering case study and architecture](invoice-engine/)
- [Technical evidence and validation boundaries](invoice-engine/technical-evidence.md)

### [AI Agent Control Plane & Governance](control-plane/)

A governance layer between what an AI agent proposes and what it may execute: authority, bounded delegation, worker supervision, stop control and recovery from unknown outcomes.

![Seven facts an AI agent system must never confuse](control-plane/media/seven-facts.jpg)

**48.0 s → 8.3 s work delivery · 131 governed delegations · 0 overlaps among 129 closed runs**

*Delivery was measured on one workstation; delegation figures come from the separate governance gateway log, December 15 to 28, 2026. Components are tested individually and integration is partial; this is not a finished autonomous agent.*

- [Engineering case study and architecture](control-plane/)
- [Technical evidence and validation boundaries](control-plane/technical-evidence.md)

## Engineering interests

- Agent tooling and Model Context Protocol (MCP)
- Local model integration and deterministic computation
- Document intelligence and structured data extraction
- Durable workflows, automation and recovery
- Test-driven development and evidence-based validation

---

Additional project case studies will be added as their public documentation is prepared.

This portfolio documents technical work without distributing the proprietary ATLABOS source code or private engineering artifacts. It does not claim third-party production deployments or security certification.
