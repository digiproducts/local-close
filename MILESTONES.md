# Milestones & acceptance tests

Total: 4,000 USD₮, paid per milestone (4 × 1,000 USD₮) on acceptance. Duration: ~8 weeks. Target SDKs: `@qvac/sdk` 0.25.x, `@tetherto/wdk-indexer-http`, `hyperswarm` + `autobase` (pinned).

## M1 — Month-end reconciliation (1,000 USD₮, weeks 1–2)

**Deliverables**
- `local-close ingest docs <folder>`: JPG/PNG receipts and invoices → `ocr()` (`OCR_LATIN`) → `completion()` with a JSON schema → validator.
- `local-close ingest bank <file.csv> --mapping <bank.map.json>`: bank statement CSV with column mapping (date, amount or debit/credit, currency, reference, counterparty, IBAN).
- `local-close ingest wallet --chain <chain> --address <address>`: USD₮ token transfers via the WDK Indexer (read-only); `--csv <file>` for a wallet export, fully offline.
- Import modes `--replace` (default) and `--append` (fingerprint deduplication). One SQLite store per company, amounts as integer minor units.
- `local-close match`: exact and 1:n matching by code; embedding-ranked suggestions (top 3) after code checks on amount and currency; unmatched → open items. `local-close review` to confirm or reject. Audit trail per match.
- `local-close report --period YYYY-MM` and `local-close ask "<question>"` with cited sources, totals computed in code.
- Adapters: `src/qvac.js` (only file importing `@qvac/sdk`), `src/wdk.js` (only file calling the WDK Indexer); `src/validate.js` pure, no AI.
- `eval/`: 60 synthetic documents (varied layouts, currencies, VAT rates, 5 deliberately bad photos), 80 bank transactions, 30 USD₮ transfers, `ground_truth.json`. `npm run eval` with extraction and matching metrics, plus the same extraction run with `SMOLVLM2_500M_MULTIMODAL_Q8_0`. Results table in README with hardware noted.

**Acceptance tests**
1. `npm ci && npx local-close ingest docs ./samples/docs` exits 0 and stores one row per image.
2. Every document row is valid or `needs_review` with a reason (`sum_mismatch`, `unknown_vat_rate`, `bad_date`, `bad_currency`, `missing_amount`, `low_ocr_confidence`). No invented values.
3. Importing the same bank file twice in default mode leaves row count and totals unchanged.
4. Zero false matches in the exact and 1:n tiers on the eval set; a test proves no suggestion becomes a match without confirmation.
5. `npm run eval` reproduces the README numbers (±2 pp; temperature 0, fixed seed).
6. With the network disabled after the first model download, ingest (docs, bank, wallet CSV), matching and report still succeed.
7. `npm test` passes ≥ 20 unit tests for validator, normaliser and matcher; the WDK path is tested against recorded responses, no API key committed.

## M2 — Annual accounts & monthly close (1,000 USD₮, weeks 3–4)

**Deliverables**
- Business-case typing for every payment (income, expense, fixed-asset purchase, own-account / own-wallet transfer, owner withdrawal or contribution, financing, tax payment) from structure: matched document type, own-account list, known counterparties.
- Category rules in fixed order (manual → counterparty IBAN / wallet address → reference pattern → confirmed document category); LLM suggestions only, human confirmation turns them into rules; `rule_conflict` on equal-rank conflicts.
- Plausibility checks in code; split bookings; asset register with straight-line depreciation; FX and USD₮ conversion at the payment-date rate from an imported rate file, stored per booking.
- `local-close statement --year YYYY`: cash-basis income & expense statement, net or gross VAT method.
- `local-close close --period YYYY-MM`: checklist (reconciled, no `needs_review`, uncategorised = 0, closing identity per account), then period lock; later corrections as adjustments in the next open month.
- Reports: month-to-date, closed month and YTD, each with prior-month and prior-year comparison.
- Eval set extended with ground-truth business-case types and categories.

**Acceptance tests**
1. Statement totals for the eval year equal totals computed directly from `ground_truth.json`.
2. Zero wrong automatic bookings on the eval set; rule coverage and suggestion accuracy published in the README.
3. Own-account and own-wallet transfers, owner flows, loans and tax payments never appear as income or expense.
4. A month with an unassigned payment or a failing closing identity cannot be closed.
5. A locked month cannot change: a later correction appears as an adjustment in the next open month with an audit entry.
6. A rule change shows the affected bookings before it is applied and touches open months only.

## M3 — Annual budget & FY forecast (1,000 USD₮, weeks 5–6)

**Deliverables**
- `local-close budget import <file>` (CSV/XLSX) or `budget from-actuals --year YYYY`; versions (original, revised) side by side.
- Budget vs. actual per month and YTD, absolute and %.
- `local-close forecast --year YYYY`: closed months = actuals; open months per category by budget, run-rate (last n months), detected recurring items or manual value; method stored per figure.
- FY outlook vs. budget; monthly liquidity view including non-P&L flows (VAT payments, loan repayments).
- Scenarios as parameters (e.g. revenue −10 %); LLM explanation of the main drivers, numbers from code.

**Acceptance tests**
1. Budget vs. actual and FY outlook totals equal an independent code-computed check on the eval year.
2. Every forecast figure names its method; recurring items detected on the eval set match the ground truth list.
3. Scenarios never change actuals or locked months.
4. The liquidity view reconciles: opening cash + inflows − outflows = closing cash for every month.

## M4 — Team sharing & group chat over P2P, release (1,000 USD₮, weeks 7–8)

**Deliverables**
- Security spike first: group encryption and key rotation on multi-writer Autobase, written up in `docs/SECURITY.md`.
- `src/p2p.js` (only file using Hyperswarm / Autobase): share a company file with a team; invite codes; roles owner, editor, commenter, read-only.
- Group threads attached to records (open item, booking, budget line, forecast month, closed period); on-device thread summaries with QVAC.
- Removing a member rotates keys for future content; content encrypted at rest.
- Local web UI on `localhost` (`local-close ui`): review queue, reports, budget and forecast, threads.
- `README.md` with a 5-minute quickstart; `docs/TUTORIAL.md` "Build a private AI finance back office with QVAC, WDK and Pears"; 2–3 minute demo video; tagged release `v1.0.0`, CHANGELOG.

**Acceptance tests**
1. Three devices on different networks share one company file and one thread with no server; edits and messages sync both ways.
2. A commenter cannot change bookings; a read-only member cannot post.
3. After removal, a member's device receives no new content and cannot decrypt content written after the removal.
4. `docs/SECURITY.md` lists the limits (metadata visible to discovery / relay nodes, offline sync, removed members keep old content, copying by participants).
5. A person who has not seen the project completes the quickstart on a fresh machine (macOS or Linux) using only the README.
6. Every tutorial snippet runs as written against the pinned SDK versions.
