# Technical evidence and validation boundaries

**Invoice Extraction & Validation Engine · Reinaldo del Orbe · ATLABOS**  
Audit date: December 28, 2026. The source audit reviewed historical local records and implemented code paths; it did not rerun the active application or full test suites. This portfolio does not represent an independent new evaluation.

## Synthetic extraction evidence

| Record | Scope | Result | Boundary |
| --- | --- | --- | --- |
| V2.1, December 26, 2026 (E05) | 48 held-out synthetic documents; PDF route, 38 text PDFs and 10 scans | 97.2% main fields; 96.7% secondary; 98.6% line-number F1; 34/48 fully exact; 0 false acceptances among 21 accepted | Consumed synthetic set, not real-invoice accuracy |
| V2.1 scan subset (E05) | 10 scans | 89.8% secondary fields; 2/10 fully exact | All ten required review |
| V2.1 timing (E05) | Same PDF-route evaluation | Median 0.9 s; p95 20.0 s per document | One local environment; no SLA |
| V2.2 paired run (E06) | Separate 48-document held-out synthetic corpus, V2.1 evaluated on the V2.2 plan | 214/228 main fields | Two unsafe acceptances |
| V2.2, December 26, 2026 (E06) | Same corpus, V2.2 PDF route | 224/228 main fields; 371/372 secondary fields; 98.9% line-number F1; 2/22 unsafe acceptances | **Release criterion failed** |
| V2.3 repair recheck (E07) | Previously exposed V2.2 set | 226/228 main fields; zero unsafe acceptances on reused set | Targeted development regression, not a fresh blind result |

The V2.1 headline result and V2.2 headline result are based on different held-out sets. Only the paired comparison within E06 uses a shared comparison population. A zero observed count on a small or exposed sample is not a zero-error guarantee.

## Additional historical measurements

- OCR04 F5 (E03): one synthetic 60-invoice development set, 404/428 correct fields, 238/435 correct lines, one wrong field without its own warning, 7.6 s/document. The delivered F10 underwent later repairs and has no equivalent fresh blind score in that series.
- Optional Docling table experiment (E10): 80 synthetic scans, 402/662 line suggestions and 29 spurious suggestions, approximately 15 seconds added per scan. Results remained advisory and required human decisions.
- Earlier product-wide audit, December 25 (E09): 5,161 passed, 8 skipped, 1 failed, of 5,170 collected tests. The failure concerned an absent demonstration database in the audit sandbox.
- V2.3 pre-final regression (E07): 5,904 passed, 6 failed, 10 skipped. Six failures were subsequently repaired and selectively retested; no clean full post-fix rerun was recorded.

These counts have distinct populations and may overlap. Do not sum the tests or extrapolate to production performance.

## Evidence register

| ID | Owner-held record |
| --- | --- |
| E01 | Installed candidate metadata and release closeout, December 26, 2026 |
| E02 | Read-only source and result-contract inspection, December 28, 2026 |
| E03 | OCR04 architecture, evaluation and technical debt, December 22, 2026 |
| E05 | V2.1 extraction precision core measurement and closeout, December 26, 2026 |
| E06 | V2.2 quality lab measurement and closeout, December 26, 2026 |
| E07 | V2.3 workflow bridge closeout, December 26, 2026 |
| E08 | Synthetic document validation measurement and audit, December 22–24, 2026 |
| E09 | Earlier consolidated product audit, December 25, 2026 |
| E10 | Document engine preservation dossier and optional table experiment, December 16, 2026 |
| E11 | Historical local packaging assessment, December 17, 2026 |

Source documents are held privately by the owner. This register provides a dated public summary without exposing implementation details or private paths.

## Remaining validation

- Fresh, permissioned real-invoice corpus with sealed ground truth, varied document types, scans and complex tables.
- Measurement of field and line accuracy, abstentions, unsafe acceptance, reviewer effort and latency for each category.
- Complete, clean post-fix regression and clean-machine packaging verification.
- Live provider integrations and production workload assessment, distinct from the local simulator demonstrations.

The product-wide tests do not establish current invoice-specific accuracy. Arithmetic validation does not authenticate the source document or authorize payment. No business ROI, external certification, or real-client precision is claimed.
