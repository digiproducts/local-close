# Milestones & acceptance tests

Total: 4,000 USD₮. Each milestone is paid on acceptance. Target SDKs: `@qvac/sdk` 0.25.x, `@tetherto/wdk-indexer-http` (pinned).

## M1 — Ingest (1,500 USD₮, week 1)

**Deliverables**
- `offline-books ingest docs <folder>`: reads JPG/PNG receipts and invoices, runs `ocr()` (`OCR_LATIN`) and `completion()` with a JSON schema, then the validator.
- `offline-books ingest bank <file.csv> --mapping <bank.map.json>`: bank statement CSV with a column mapping (date, amount or debit/credit, currency, reference, counterparty, IBAN).
- `offline-books ingest wallet --chain <chain> --address <address>`: USD₮ token transfers via the WDK Indexer (read-only). `--csv <file>` imports a wallet export instead, fully offline.
- Import modes: `--replace` (default: the previous rows of the same source are replaced) and `--append` (new rows only, deduplicated by fingerprint).
- `close.sqlite`: tables `documents`, `payments`, `issues`, `sources`; amounts as integer minor units.
- `receipts.jsonl`: raw OCR text + extracted fields per document, for transparency.
- `src/qvac.js` (only file importing `@qvac/sdk`), `src/wdk.js` (only file calling the WDK Indexer), `src/validate.js` (pure functions, no AI).
- Synthetic samples: 10 documents, 1 bank CSV, 1 wallet CSV in `samples/`.

**Acceptance tests**
1. `npm ci && npx offline-books ingest docs ./samples/docs` exits 0 and stores one row per image.
2. Every document row has either all required fields valid, or `status=needs_review` with a reason (`sum_mismatch`, `unknown_vat_rate`, `bad_date`, `bad_currency`, `missing_amount`, `low_ocr_confidence`). No row contains an invented value.
3. Importing the same bank file twice in default mode leaves row count and totals unchanged; `--append` with an overlapping file adds only new rows.
4. `npm test` passes ≥ 20 unit tests for validator and normaliser, incl. rounding edge cases and debit/credit sign handling.
5. With the network disabled after the first model download, document, bank and wallet-CSV ingest still succeed.
6. The WDK Indexer path is covered by tests against recorded responses; no API key is committed.

## M2 — Reconciliation + eval (1,500 USD₮, early week 2)

**Deliverables**
- `offline-books match`: 
  - **exact** (code only): equal amount to the cent, equal currency, configurable date window (default ±10 days), plus invoice number / reference / IBAN / wallet address match.
  - **1:n**: one payment settles up to 5 open documents of the same counterparty whose sum equals the payment exactly (bounded search).
  - **suggested**: for unmatched payments, `embed()` (`GTE_LARGE_FP16`) ranks candidate documents; candidates that fail the amount or currency check in code are dropped; top 3 are stored as suggestions.
  - **unmatched**: everything else becomes an open item.
- `offline-books review`: interactive confirm / reject of suggestions and `needs_review` documents.
- Audit trail per match: tier, rule or confirming user, timestamp.
- `eval/`: 60 synthetic documents (varied layouts, currencies, VAT rates, 5 deliberately bad photos), 80 bank transactions, 30 USD₮ transfers, `ground_truth.json` with fields and matches.
- `npm run eval`: extraction accuracy per field, `needs_review` rate, false-accept rate, auto-match precision and coverage, suggestion hit rate in the top 3, seconds per document.
- Baseline: the same extraction eval with a multimodal model (`SMOLVLM2_500M_MULTIMODAL_Q8_0`) reading the image directly.
- Results table in README with hardware noted.

**Acceptance tests**
1. Zero false matches in the exact and 1:n tiers on the eval set.
2. `npm run eval` reproduces the README numbers (±2 pp; LLM sampling fixed via seed / temperature 0).
3. A test proves that no suggestion becomes a match without an explicit confirmation.
4. Every stored match has a complete audit-trail entry.

## M3 — Close report, docs & release (1,000 USD₮, end of week 2)

**Deliverables**
- `offline-books report --period YYYY-MM`: `close.md` + `close.json` with matched items, open payables, open receivables, payments without document, `needs_review` list and totals by category — all computed by code.
- `offline-books ask "<question>"`: retrieves matching records, filters and sums in code, the LLM phrases the answer and lists its sources.
- `README.md` with a 5-minute quickstart.
- `docs/TUTORIAL.md`: "Build a private AI month-end close with QVAC and WDK" — OCR, structured output, deterministic validation, wallet import, reconciliation, in five steps with code.
- 2–3 minute demo video (screen recording).
- Tagged release `v1.0.0`, Apache-2.0, CHANGELOG.

**Acceptance tests**
1. For the eval period, every total in `close.json` equals the total computed directly from `ground_truth.json`.
2. For 10 scripted `ask` questions, the reported totals equal the ground truth and every answer lists its source records.
3. A person who has not seen the project completes the quickstart on a fresh machine (macOS or Linux) using only the README.
4. Every code snippet in the tutorial runs as written against the pinned SDK versions.
