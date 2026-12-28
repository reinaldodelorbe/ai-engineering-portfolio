# NEXO — Technical Evidence

**Evidence cut-off: December 27, 2026**

This summary is based on recorded internal engineering mission reports, resource inventory records, acceptance artifacts and benchmark results. It does not represent an independent public audit or a fresh rerun. The underlying proprietary code and internal logs remain private.

## Inventory

| Recorded category | Count |
| --- | ---: |
| Registered entries | 232 |
| Integrated | 111 |
| Verified | 74 |
| Admitted | 7 |
| Discovered | 17 |
| Blocked | 20 |
| Deprecated | 3 |

The 111 integrated entries include seven embedded components. The gateway inventory records 104 selectable resources and 84 callable capabilities. Registry states must not be interpreted as broad accuracy or availability certification.

## Test evidence

| Milestone | Recorded result | Scope |
| --- | --- | --- |
| Initial acceptance, Dec 25 | 14/14 checks; 89 automated tests passed | Selected local operations and expected refusals |
| Integration milestone, Dec 25 | 21/21 checks; 107 automated tests passed | Selected MCP and orchestration paths |
| Recovery, Dec 27 | 122/122 synthetic cases | 65 capability/resource combinations, representing 63 sampled resources |
| Toolbox routing, Dec 27 | 46/46 cases | 28 sampled resources |
| NEXO regression, Dec 27 | 115/115 passing | Mission regression suite |
| Wider governance, Dec 27 | 537 passed, 4 failed | Remaining failures were reported in an untested client integration area |

These suites may overlap and must not be summed. Passing tests establish only the behavior covered by their fixtures and acceptance criteria.

## Sampled operation timings

| Operation | Recorded observation | Qualification |
| --- | ---: | --- |
| Deterministic-resource calls | ~0.47 s median; 6.5 s maximum | Small recovery-mission cases |
| PDFium text extraction | 0.5 s | Single historical probe |
| Tesseract OCR | 0.8 s | Historical probe |
| RapidOCR | 3.2 s | Historical probe using a different case |
| Docling structure extraction | 14.0 s | Single historical probe |
| Semantic search over 4,590 fragments | 97 s first use; 2.7 s after reuse | Historical observation; corpus and reuse state matter |

Different input cases do not provide a controlled comparison between OCR engines.

## Initial local coding model benchmark

| Tested configuration | Cases passed | Generated tokens/s |
| --- | ---: | ---: |
| 7B model | 4/7 | 65.09–83.47 |
| 14B model | 6/7 | 24.66–43.73 |

Both configurations failed the exact-arithmetic case. This is evidence for using exact computation where appropriate, not a universal ranking of model quality. The benchmarks are historical and do not measure current end-to-end gateway throughput.

## What remains unproven

- Accuracy on representative, authorized real-world customer documents.
- Sustained production reliability, p95 latency and concurrent-user throughput.
- Complete acceptance of all configured client integrations.
- Quantified reductions in external API calls, cost or engineering time.
- Redistribution rights for every underlying component or model.

NEXO does not automatically make external model calls. Other systems may make separately authorized calls; this is not a guarantee that all data in an entire deployment remains local.
