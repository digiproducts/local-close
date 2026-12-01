# Milestones & acceptance tests

Total: 4,000 USD₮. Each milestone is paid on acceptance. Target SDK: `@qvac/sdk` 0.25.x.

## M1 — Extraction pipeline (1,500 USD₮, week 1–2)

**Deliverables**
- `offline-books ingest <folder>`: reads JPG/PNG receipts, runs `ocr()` (`OCR_LATIN`) and `completion()` with a JSON schema, then the validator.
- Output: `ledger.csv`, `review.md`, and `receipts.jsonl` (raw OCR text + extracted fields per receipt, for transparency).
- `src/qvac.js`: the only file that imports `@qvac/sdk`.
- `src/validate.js`: pure functions, no AI.
- 10 synthetic sample receipts in `samples/`.

**Acceptance tests**
1. `npm ci && npx offline-books ingest ./samples` exits 0 and writes `ledger.csv` with one row per image.
2. Every row has either all required fields valid, or `status=needs_review` with a reason (`sum_mismatch`, `unknown_vat_rate`, `bad_date`, `bad_currency`, `low_ocr_confidence`). No row contains an invented value.
3. `npm test` passes the validator unit tests (≥ 15 cases incl. rounding edge cases).
4. With the network disabled after the first model download, the same command still succeeds.

## M2 — Ask + eval + benchmark (1,500 USD₮, week 3)

**Deliverables**
- `offline-books ask "<question>"`: embeds receipts with `embed()` (`GTE_LARGE_FP16`), retrieves matches, filters by date/category in code, computes totals in code, and lets the LLM phrase the answer.
- `eval/`: 40 synthetic receipts (varied layouts, currencies, VAT rates, 5 deliberately bad photos) + `ground_truth.json`.
- `npm run eval`: field-level accuracy per field, `needs_review` rate, false-accept rate (wrong value that passed validation), seconds per receipt.
- Baseline comparison: same eval with a multimodal model (`SMOLVLM2_500M_MULTIMODAL_Q8_0`) reading the image directly.
- Results table in README with hardware noted.

**Acceptance tests**
1. `npm run eval` reproduces the README numbers (±2 pp; LLM sampling fixed via seed/temperature 0).
2. Each `ask` answer lists the source file names it used.
3. For 10 scripted questions, the reported total equals the total computed directly from `ground_truth.json`.

## M3 — Docs & release (1,000 USD₮, week 4)

**Deliverables**
- `README.md` with a 5-minute quickstart.
- `docs/TUTORIAL.md`: "Build a private AI finance tool with QVAC" — OCR, structured output, deterministic validation, embeddings, in four steps with code.
- 2–3 minute demo video (screen recording).
- Tagged release `v1.0.0`, Apache-2.0, CHANGELOG.

**Acceptance tests**
1. A person who has not seen the project completes the quickstart on a fresh machine (macOS or Linux) using only the README.
2. Every code snippet in the tutorial runs as written against the pinned SDK version.
