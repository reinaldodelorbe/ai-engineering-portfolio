# NEXO — Local-First AI Gateway

**Engineering case study · Reinaldo del Orbe · ATLABOS**

NEXO is an implemented internal engineering gateway that provides a single local interface to deterministic tools, specialist engines and AI models. It is designed to reduce unnecessary reliance on language models for tasks that can be solved with exact computation, while keeping model-assisted work subject to verification.

![NEXO inventory, test results and benchmark dashboard](media/technical-evidence.png)

*Recorded engineering evidence; benchmark sets have distinct scopes and are not summed.*

## Project at a glance

| Capability | Recorded inventory (December 27, 2026) |
| --- | ---: |
| Callable capabilities | 84 |
| Selectable resources | 104 |
| Integrated registry entries | 111 |
| Total registry entries | 232 |

Seven integrated entries are internal components rather than independently selectable resources. Registry counts describe a dated inventory, not a guarantee of accuracy or current runtime availability for every resource.

## Engineering challenge

AI engineering workflows often mix exact operations—arithmetic, structured data validation, code inspection and document parsing—with tasks that benefit from language models. Sending every operation to a model can introduce unnecessary uncertainty and compute overhead.

NEXO addresses this by discovering admitted local capabilities, checking for a valid reusable result, selecting suitable resources and recording execution outcomes.

## Architecture

![Conceptual NEXO architecture map](media/architecture-map.jpg)

*Illustrative architecture diagram generated from project documentation using NotebookLM. Resource bands are logical groupings, not a claim of security isolation. The flow below describes the routing policy.*

```mermaid
flowchart TD
  A["Engineering clients"] --> B["MCP / CLI / Python"]
  B --> C["NEXO gateway: discovery and routing"]
  C --> D{"Valid reusable result?"}
  D -->|Yes| R["Return result and metadata"]
  D -->|No| E["Select admitted local resource"]
  E --> F["Deterministic tools"]
  E --> G["Specialist engines"]
  E --> H["Local models"]
  F --> J{"Execution outcome"}
  G --> J
  H --> J
  J -->|Success| R
  J -->|Recoverable failure| E
  J -->|Invalid request or denied access| K["Stop and explain"]
  E -->|No suitable local resource| L["Escalation required"]
```

The intended preference is reusable results, deterministic tools, specialist engines, smaller local models, then larger local models. Candidate selection also considers task suitability, resource availability, recorded profiles and recent failures. When no suitable local capability is available, NEXO reports that escalation is necessary; it does not autonomously invoke paid external models.

Engine and language-model outputs are marked for verification. Model-generated proposals do not independently grant execution authority.

## Technology stack

| Area | Examples of integrated technology |
| --- | --- |
| Application and persistence | Python, SQLite |
| Local AI | Ollama, specialist local inference runtimes |
| Computation and optimization | SymPy, Z3, OR-Tools |
| Documents and OCR | PDFium, Tesseract, RapidOCR, Docling |
| Structured data | DuckDB, SQLGlot |
| Code analysis | Ruff, tree-sitter |
| Search and matching | RapidFuzz, local embeddings and rerankers |
| Media processing | FFmpeg |

The project uses open-source components; NEXO itself is not released as open-source software.

## Demonstrated workflows

- **Document processing:** PDF text extraction, OCR for scanned inputs and deterministic arithmetic validation on synthetic samples.
- **Code engineering:** syntax analysis, structural inspection and local model-assisted proposals, with behavioral verification.
- **Data validation:** schema checks, table profiling and read-only SQL queries.
- **Knowledge retrieval:** keyword and semantic search, with local embeddings and reranking.
- **Governed tool selection:** resource discovery, selection previews and verification-aware result handling.

## Validation

During the December 27, 2026 recovery milestone, recorded results included:

| Test set | Result |
| --- | --- |
| NEXO regression suite | 115/115 passing |
| Synthetic recovery cases | 122/122 passing across 65 combinations representing 63 resources |
| Toolbox routing cases | 46/46 passing across 28 resources |
| Wider governance suite | 537 passed, 4 failed |

A measured set of deterministic-resource calls reported a median of approximately 0.47 seconds and a maximum of 6.5 seconds. These are small test cases, not production latency guarantees.

[View the detailed technical evidence and limitations →](technical-evidence.md)

## Scope and maturity

![Evidence boundary: measured synthetic demonstrations versus future customer validation](media/evidence-boundary.jpg)

*Illustrative evidence-boundary diagram generated from project documentation using NotebookLM. Its internal reference labels are schematic; see [technical evidence](technical-evidence.md) for the public record.*

This case study documents an implemented internal engineering system, not a certified production service or a customer deployment. Most validation used small or synthetic inputs. Real-world accuracy, sustained reliability, concurrency and workload-level cost savings remain to be measured. Some local model outputs were incorrect in tests, which is why verification and deterministic alternatives are essential.

---

**Intellectual property:** This repository contains public-facing case-study documentation only. NEXO's proprietary implementation, private repositories and internal operational artifacts are not distributed here.
