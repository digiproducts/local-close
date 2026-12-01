# Grant Proposal: Offline Books — a private, local-first AI bookkeeping assistant on QVAC

> Category: Applications built on Tether's open stack + Documentation / onboarding
> Requested amount: **4,000 USD₮**, paid per milestone (1,500 / 1,500 / 1,000)
> Duration: ~4 weeks after contract
> License: Apache-2.0 (same as `@qvac/sdk`)
> Target SDK: `@qvac/sdk` 0.25.x (pinned; upgrades documented)

## One-line summary
An open-source CLI that reads receipts and invoices **fully offline** with QVAC OCR, turns them into structured ledger rows with a local LLM (JSON-schema constrained), checks every number with deterministic code, and answers questions about your spending with local embeddings — **no cloud, no API keys, no data leaving the device**.

## Problem
Small businesses, freelancers and finance teams still type receipts into spreadsheets or upload them to cloud OCR / AI services. Financial documents are among the most sensitive data a person owns: names, addresses, IBANs, spending patterns. Today, "AI for bookkeeping" almost always means sending that data to a third-party server.

There is also no end-to-end reference showing developers how to combine several QVAC capabilities (OCR + LLM + embeddings) into one practical, reliable pipeline — most examples demonstrate a single capability in isolation.

## Solution
**Offline Books** is a Node.js CLI plus an optional read-only localhost UI:

1. **Read** — `ocr()` with `OCR_LATIN` extracts text blocks (with confidence) from receipt images (JPG/PNG).
2. **Extract** — `completion()` with `responseFormat: { type: 'json_schema' }` turns OCR text into a fixed schema: `date, vendor, net, vat_rate, vat, gross, currency, category, confidence`.
3. **Validate (no AI)** — deterministic checks: `net + vat = gross` (±0.01), VAT rate within a configured set, parseable date, ISO-4217 currency. Anything that fails is flagged `needs_review` — the tool never guesses a value.
4. **Ask** — `embed()` indexes every receipt locally; questions like *"What did I spend on software in Q3?"* retrieve the matching receipts and the **sum is computed by code from the validated table**, with each answer citing its source files. The LLM only phrases the answer; it never does arithmetic.
5. **Export** — `ledger.csv` (one row per receipt) + `review.md` listing everything that needs a human look.

Design principle: **numbers are deterministic, words are AI.** This makes a small on-device model good enough for finance work, because every figure is either read from the document and verified, or computed by code.

## Why this matters for the QVAC ecosystem
- **Multi-capability reference app:** OCR, structured-output LLM and embeddings in one real workflow, with a thin adapter layer that other developers can copy.
- **Honest benchmark:** a public eval set of 40 synthetic receipts with ground truth; field-level accuracy, `needs_review` rate and seconds per receipt on a laptop CPU, plus a comparison against a single multimodal model (`SMOLVLM2_500M_MULTIMODAL_Q8_0`) reading the image directly. Useful data for anyone choosing a QVAC pipeline.
- **Onboarding content:** a step-by-step tutorial "Build a private AI finance tool with QVAC" that takes a developer from `npm install @qvac/sdk` to a working pipeline.
- **Clear story for users:** privacy is the strongest argument for local AI, and finance is where people feel it most. The build is documented publicly (X threads per milestone), tagging QVAC.

## Deliverables & milestones
| # | Deliverable | Acceptance criteria | Amount |
|---|---|---|---|
| M1 | CLI: OCR → JSON-schema extraction → deterministic validator → `ledger.csv` + `review.md` | `offline-books ingest ./samples` produces a valid CSV on the sample set; unit tests for the validator pass in CI; runs with no network after first model download | 1,500 USD₮ |
| M2 | `offline-books ask "<question>"` with local embeddings and cited answers; eval set (40 synthetic receipts + ground truth); benchmark script and results table in README, incl. VLM comparison | `npm run eval` reproduces the published numbers; every answer lists the source files; totals match a code-computed check | 1,500 USD₮ |
| M3 | Tutorial, 5-minute quickstart, demo video, v1.0.0 release | A person unfamiliar with the project completes the quickstart on a fresh machine following the README only | 1,000 USD₮ |

Full acceptance tests: see `MILESTONES.md`.

## Out of scope (deliberately)
Tax logic or advice, country-specific accounting export formats, bank connections, mobile app, PDF rasterisation (documented as a pre-step with an external tool). These are listed in the README as possible follow-up tasks.

## Technical notes
- Runtime: Node.js with `@qvac/sdk` (the SDK starts its own Bare worker). Models are fetched once via the QVAC registry, then everything runs offline.
- Models (defaults, configurable): `OCR_LATIN`, a small instruct LLM (e.g. `QWEN3_600M_INST_Q4` or `LLAMA_3_2_1B_INST_Q4_0`, final choice from the eval), `GTE_LARGE_FP16` embeddings.
- Vector store: in-process, no server (QVAC turbovec or SQLite-vector, as in the SDK's RAG examples).
- All QVAC calls sit behind one adapter module, so SDK upgrades touch one file.
- Eval data is synthetic (generated receipts), so the repository contains no real personal or financial data.

## About me
René Horvath — Fractional CFO and Managing Director, based in Vienna and Zurich. I work where finance meets decisions: cross-border structures, controlling and reporting for founders and companies. That work taught me one rule I also apply to AI: every figure must come from a source document or be computed by code; AI explains, it never invents numbers. Offline Books brings that rule to local AI, so finance data never has to leave the device.

- LinkedIn: https://www.linkedin.com/in/renehorvath/
- X (building in public): [@rjhorvath](https://x.com/rjhorvath)
- GitHub: [digiproducts](https://github.com/digiproducts)

## Disclaimer
The tool extracts and organises information. It is not tax, legal or accounting advice.
