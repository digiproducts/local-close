# Architecture

```
receipt images (JPG/PNG)
        │
        ▼
 ┌──────────────┐   text blocks + confidence
 │ QVAC ocr()   │──────────────────────────────┐
 │ OCR_LATIN    │                              │
 └──────────────┘                              ▼
                                ┌──────────────────────────────┐
                                │ QVAC completion()            │
                                │ responseFormat: json_schema  │
                                │ → date, vendor, net, vat_rate│
                                │   vat, gross, currency,      │
                                │   category, confidence       │
                                └──────────────┬───────────────┘
                                               ▼
                                ┌──────────────────────────────┐
                                │ validate.js  (NO AI)         │
                                │ net+vat=gross ±0.01          │
                                │ vat_rate ∈ config            │
                                │ ISO date, ISO-4217 currency  │
                                │ OCR confidence ≥ threshold   │
                                └───────┬──────────────┬───────┘
                                   ok   │              │ fail
                                        ▼              ▼
                                  ledger.csv      review.md (needs_review + reason)
                                        │
                                        ▼
                         ┌───────────────────────────────┐
  question ───────────►  │ QVAC embed() GTE_LARGE_FP16   │  local vector index
                         │ retrieve matching receipts    │
                         └──────────────┬────────────────┘
                                        ▼
                         filters + SUM in code (from ledger)
                                        ▼
                         QVAC completion(): phrase answer,
                         cite source files, no arithmetic
```

## Rules
1. **Numbers are deterministic, words are AI.** The LLM may copy a number from the document into the schema; it never computes one. Totals come from code.
2. **Never guess.** A value that fails validation is flagged, not repaired by the model.
3. **One adapter.** Only `src/qvac.js` imports `@qvac/sdk`.
4. **Offline after setup.** Models download once via the QVAC registry; the pipeline then needs no network.
5. **No real data in the repo.** Samples and eval set are synthetic.

## Layout
```
bin/offline-books.js     CLI entry (ingest | ask | eval)
src/qvac.js              loadModel / ocr / completion / embed / unloadModel
src/extract.js           prompt + JSON schema
src/validate.js          pure checks
src/index.js             vector index + retrieval
src/export.js            CSV + review report
eval/                    synthetic receipts + ground_truth.json + run.js
docs/TUTORIAL.md
```
