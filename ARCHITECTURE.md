# Architecture

## Grant 1 — Offline Books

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
 offline-books review  (human confirms / rejects, audit trail)
        ▼
 report.js: close.md + close.json — all totals computed in code
        ▼
 ask: retrieve → filter + SUM in code → QVAC completion() phrases
      the answer and cites sources (no arithmetic)
```

## Rules
1. **Numbers are deterministic, words are AI.** The LLM may copy a number from a document into the schema; it never computes one. Totals come from code.
2. **Never guess.** A value that fails validation is flagged, not repaired by the model.
3. **AI proposes, code checks, a human decides.** Embeddings only rank candidates; a match is created by an exact rule or by an explicit confirmation.
4. **Every match is explainable.** Each match stores its tier, rule or confirming user, and a timestamp.
5. **Re-import replaces.** Loading a source again replaces its previous rows; append mode deduplicates by fingerprint.
6. **Read-only on money.** The tool never signs or sends transactions.
7. **One adapter per SDK.** Only `src/qvac.js` imports `@qvac/sdk`; only `src/wdk.js` talks to the WDK Indexer.
8. **Offline after setup.** Models download once. The only optional network call is the wallet sync, which sends wallet addresses only; a wallet CSV keeps everything offline.
9. **No real data in the repo.** Samples and eval set are synthetic.

## Layout
```
bin/offline-books.js       CLI entry (ingest | match | review | report | ask | eval)
src/qvac.js              loadModel / ocr / completion / embed / unloadModel
src/wdk.js               token transfers via WDK Indexer, wallet CSV import
src/extract.js           prompt + JSON schema
src/validate.js          pure checks
src/normalize.js         bank mapping, minor units, fingerprints, replace/append
src/store.js             SQLite schema + queries
src/match.js             exact, 1:n, suggestions
src/report.js            close.md + close.json
src/ask.js               retrieval, filters, sums, cited answers
eval/                    synthetic documents, transactions, transfers, ground_truth.json, run.js
docs/TUTORIAL.md
```

## Outlook — Grant 4: shared mandates & group chat (not part of this grant)

Sketch only; the design is validated in a spike at the start of that grant.

```
 CFO ── CEO ── accountant ── auditor ── board member …   (n members per mandate)
   \      |         |            |          /
    └─── Hyperswarm (peer discovery + NAT traversal, Noise-encrypted) ───┘
                              │
              multi-writer Autobase per mandate
              ├─ mandate data (reconciled ledger, open items, report)
              ├─ threads attached to items (open item, budget line, forecast month, closed period)
              └─ membership log: invites, roles, removals
```

- **Group, not 1:1:** any number of members per mandate; each member device is a writer. A CFO holds many mandates, each with its own team.
- **Roles:** owner, editor, commenter, read-only. Only owners invite or remove.
- **Encryption:** end-to-end in transit; content additionally encrypted at rest. Removing a member rotates the key for all future content.
- **No server:** members sync directly. A team can run its own always-on peer so messages arrive while laptops are closed; no third party stores anything.
- **On-device AI:** QVAC summarises a thread locally; nothing is sent out.
- **Documented limits:** discovery and relay nodes see IP addresses, not content; removed members keep what they already received; a deleted message is hidden, not erased from devices that already have it; no technology stops a participant from copying content.
