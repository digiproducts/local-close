# Architecture

## Module A — month-end reconciliation (M1)

```
receipts / invoices        bank statement CSV        USD₮ wallet
   (JPG/PNG)                 + column mapping        (WDK Indexer, read-only,
       │                            │                  or wallet CSV)
       ▼                            │                        │
 ┌──────────────┐                   │                        │
 │ QVAC ocr()   │                   │                        │
 │ OCR_LATIN    │                   │                        │
 └──────┬───────┘                   │                        │
        ▼                           │                        │
 ┌──────────────────────────┐       │                        │
 │ QVAC completion()        │       │                        │
 │ json_schema extraction   │       │                        │
 └──────┬───────────────────┘       │                        │
        ▼                           ▼                        ▼
 ┌──────────────────────────────────────────────────────────────────┐
 │ validate.js + normalize.js   (NO AI)                             │
 │ net+vat=gross ±0.01 · VAT rate ∈ config · ISO date · ISO-4217     │
 │ integer minor units · fingerprints · replace / append per source │
 └──────┬───────────────────────────────────────────────┬───────────┘
        │ ok                                             │ fail
        ▼                                                ▼
   close.sqlite  (documents, payments, sources)     issues: needs_review + reason
        │
        ▼
 ┌──────────────────────────────────────────────────────────────────┐
 │ match.js                                                         │
 │ 1. exact   (code): amount, currency, date window, ref/IBAN/addr  │
 │ 2. 1:n     (code): ≤5 open docs, sum == payment                  │
 │ 3. suggest (AI proposes): QVAC embed() ranks candidates,         │
 │            code re-checks amount + currency → top 3              │
 │ 4. unmatched → open items                                        │
 └──────┬───────────────────────────────────────────────────────────┘
        ▼
 local-close review  (human confirms / rejects, audit trail)
        ▼
 report.js: period report — all totals computed in code
        ▼
 ask: retrieve → filter + SUM in code → QVAC completion() phrases
      the answer and cites sources (no arithmetic)
```

## Modules B and C — annual accounts, monthly close, budget, forecast (M2, M3)

```
 reconciled payments + confirmed documents
        │
        ▼
 route.js   (NO AI decides)
 1. business-case type from structure: document type, own accounts / wallets,
    known counterparties → income | expense | asset | transfer | owner | financing | tax
 2. category by rule order: manual → IBAN / wallet address → reference → document
    (LLM may suggest; a human confirms; confirmed choice becomes a rule)
 3. plausibility checks, splits, FX / USD₮ at payment-date rate, depreciation
        │
        ▼
 close.js   checklist → closing identity per account → period lock
        │                (corrections = adjustments in the next open month)
        ▼
 statement.js   cash-basis income & expense statement · MTD / month / YTD
        │
        ▼
 budget.js + forecast.js
   budget versions · budget vs. actual
   FY forecast: closed months = actuals; open months = budget | run-rate |
   recurring items | manual, method stored per figure · liquidity view · scenarios
```

## Rules
1. **Numbers are deterministic, words are AI.** The LLM may copy a number from a document into the schema; it never computes one. Totals come from code.
2. **Never guess.** A value that fails validation is flagged, not repaired by the model.
3. **AI proposes, code checks, a human decides.** Embeddings only rank candidates; a match is created by an exact rule or by an explicit confirmation.
4. **Every match is explainable.** Each match stores its tier, rule or confirming user, and a timestamp.
5. **Re-import replaces.** Loading a source again replaces its previous rows; append mode deduplicates by fingerprint.
6. **Read-only on money.** The tool never signs or sends transactions.
7. **One adapter per SDK.** Only `src/qvac.js` imports `@qvac/sdk`; only `src/wdk.js` talks to the WDK Indexer; only `src/p2p.js` uses Hyperswarm / Autobase.
8. **Offline after setup.** Models download once. Optional network use: the wallet sync (wallet addresses only; a wallet CSV keeps everything offline) and encrypted peer-to-peer sync between team members' own devices.
9. **Closed months never change silently.** Corrections after a period lock are adjustments in the next open month.
10. **No real data in the repo.** Samples and eval set are synthetic.

## Layout
```
bin/local-close.js       CLI entry (ingest | match | review | report | ask | statement | close | budget | forecast | share | ui | eval)
src/qvac.js              loadModel / ocr / completion / embed / unloadModel
src/wdk.js               token transfers via WDK Indexer, wallet CSV import
src/extract.js           prompt + JSON schema
src/validate.js          pure checks
src/normalize.js         bank mapping, minor units, fingerprints, replace/append
src/store.js             SQLite schema + queries
src/match.js             exact, 1:n, suggestions
src/report.js            period report
src/route.js             business-case typing, category rules, plausibility, FX, depreciation
src/close.js             checklist, closing identity, period lock, adjustments
src/statement.js         income & expense statement, MTD / month / YTD
src/budget.js            budget versions, budget vs. actual
src/forecast.js          FY forecast, liquidity view, scenarios
src/p2p.js               Hyperswarm / Autobase, invites, roles, key rotation
src/threads.js           group threads on records, on-device summaries
ui/                      local web UI served on localhost
src/ask.js               retrieval, filters, sums, cited answers
eval/                    synthetic documents, transactions, transfers, ground_truth.json, run.js
docs/TUTORIAL.md
docs/SECURITY.md
```

## Module D — team sharing & group chat over P2P (M4)

Group encryption and key rotation are validated in a short security spike at the start of M4.

```
 CFO ── CEO ── accountant ── auditor ── board member …   (n members per mandate)
   \      |         |            |          /
    └─── Hyperswarm (peer discovery + NAT traversal, Noise-encrypted) ───┘
                              │
              multi-writer Autobase per mandate
              ├─ company data (ledger, closes, budget, forecast)
              ├─ threads attached to items (open item, booking, budget line, forecast month, closed period)
              └─ membership log: invites, roles, removals
```

- **Group, not 1:1:** any number of members per mandate; each member device is a writer. A CFO holds many mandates, each with its own team.
- **Roles:** owner, editor, commenter, read-only. Only owners invite or remove.
- **Encryption:** end-to-end in transit; content additionally encrypted at rest. Removing a member rotates the key for all future content.
- **No server:** members sync directly. A team can run its own always-on peer so messages arrive while laptops are closed; no third party stores anything.
- **On-device AI:** QVAC summarises a thread locally; nothing is sent out.
- **Documented limits:** discovery and relay nodes see IP addresses, not content; removed members keep what they already received; a deleted message is hidden, not erased from devices that already have it; no technology stops a participant from copying content.
