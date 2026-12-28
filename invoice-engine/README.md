# Invoice Extraction & Validation Engine

**Engineering case study · Reinaldo del Orbe · ATLABOS**  
Evidence cutoff: December 28, 2026. Installed local candidate: product 1.0.0 / V2.3 Workflow Bridge.

This case study presents the document-extraction and validation engine of Invoice Intelligence. It focuses on traceable document processing, deterministic business arithmetic, reviewable results and evidence-based quality gates. It does not present the wider Invoice Intelligence or Financial Intelligence product as a completed commercial system.

![Invoice engine verification dashboard](media/technical-evidence.png)

*Historical synthetic measurements on defined evaluation populations; see [technical evidence](technical-evidence.md) for denominators, scope and limitations.*

## Engineering challenge

Invoices vary in layout, language, file quality, currency and structure. A plausible-looking result is insufficient: a purchase order can be confused with an invoice number, a credit-note title with a supplier, or a subtotal with the total.

The implemented approach preserves original inputs, routes each page according to its available text or image, extracts fields and line items, retains source evidence, and validates observed amounts using exact decimal arithmetic. Unresolved values remain visible and can be routed to human review.

## Architecture

```mermaid
flowchart TD
  A["Local document or configured capture source"] --> B["Content checks, original preservation, duplicate handling"]
  B --> C["Durable local queue"]
  C --> D{"Usable native page text?"}
  D -->|Yes| E["PDF text extraction"]
  D -->|No| F["Local OCR"]
  E --> G["Document classification and precision extraction"]
  F --> G
  G --> H["Field and line-item evidence / normalization"]
  H --> I["Exact decimal consistency checks"]
  I --> J["Human review and correction"]
  J -->|Approved| K["Structured record and export"]
  J -->|Unresolved| L["Exception / review state"]
```

![Page-level PDF and OCR routing](media/page-routing.jpg)

*Illustrative routing diagram generated with NotebookLM from the case-study sources; it represents a conceptual page-level decision, not an implementation contract.*

## Implemented capabilities

| Component | Demonstrated scope |
| --- | --- |
| Document intake | Local files, original preservation, duplicate handling and durable queue |
| PDF and OCR | Native PDF text, local OCR, image preprocessing and page-route metadata |
| Classification and extraction | Invoice and credit-note classification, header fields and positioned line items |
| Validation | Exact decimal checks for line extensions, subtotals, printed tax and totals, currency precision, dates and credit-note signs |
| Provenance and uncertainty | Source evidence, unresolved states, correction history and reviewer decisions |
| Review and export | Review of fields and rows; structured JSON, CSV and XLSX outputs |

Missing printed operands are not automatically treated as zero. Arithmetic consistency is not proof of authenticity, tax compliance or authorization to pay. Local-model proposals and optional table suggestions require appropriate verification. Image-derived readings require human review under the documented evaluation policy.

## Technology stack

- **Python, SQLite, WebView2** for local application processing, persisted state and the user interface.
- **pypdfium2, RapidOCR, OpenCV and Pillow** for document reading and image preparation.
- Python **Decimal** for deterministic financial computations.
- Optional **Tesseract** numeric rereading, **Docling/TableFormer** table suggestions and **Qwen** local-model proposals, subject to availability and verification.

The precision core includes model-free profiles. The optional specialist engines have narrower evidence and may require separately installed local assets. NEXO was used as an engineering/audit tool, not as a production dependency of the extraction pipeline in the reviewed evidence.

## Evaluation and defect repair

The V2.1 held-out synthetic PDF-route evaluation recorded 97.2% main fields, 96.7% secondary fields and 98.6% line-number F1 on 48 documents (38 text PDFs and 10 scans); 34/48 documents were fully exact. Median latency was 0.9 seconds; p95 was 20.0 seconds. The scanned subset was weaker: only 2/10 fully exact, and all ten required review.

V2.2 improved main-field results on a separate synthetic corpus, but failed its release criterion when two out of 22 accepted documents contained a wrong supplier field. V2.3 repaired the observed defect and rechecked the **already exposed** V2.2 corpus. The recheck reported 226/228 main fields and zero unsafe acceptances on that reused set; it was not a new blind validation.

![V2.3 targeted repair and evidence limits](media/repair-evidence.jpg)

*Conceptual visual summary generated from project records using NotebookLM. The product-wide suite totals shown refer to different historical snapshots; they are not additive.*

[View detailed technical evidence and limitations](technical-evidence.md).

## Use cases and maturity

The local demonstrations support document intake, mixed PDF/OCR processing, exception triage, human correction, and reviewed structured exports. Accounting handoff was exercised against local QuickBooks and Xero simulators; no live provider certification is claimed.

The current status is **working local candidate; synthetic evidence; real-invoice validation pending**. No customer accuracy, sustained production throughput, commercial savings or enterprise deployment is established by this case study. Fresh permissioned real-invoice evaluation, a clean full post-fix regression, and clean-machine packaging checks remain necessary.

---

**Intellectual property:** public-facing documentation and illustrative visuals only. The proprietary ATLABOS implementation, private repositories, contracts and actual invoice data are not distributed here.
