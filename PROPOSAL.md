# Grant Proposal: Local Close — private, local-first month-end reconciliation on QVAC + WDK

> Category: Applications built on Tether's open stack (QVAC + WDK) + Documentation / onboarding
> Requested amount: **4,000 USD₮**, paid per milestone (1,500 / 1,500 / 1,000)
> Duration: ~2 weeks after contract
> License: Apache-2.0 (same as `@qvac/sdk`)
> Target SDKs: `@qvac/sdk` 0.25.x, `@tetherto/wdk-indexer-http` (both pinned; upgrades documented)

## One-line summary
An open-source CLI that closes the month for a small company **without the cloud**: it reads receipts and invoices with QVAC OCR and a local LLM, imports bank statements and **USD₮ wallet transfers (WDK)**, and **reconciles documents against payments**: deterministic matching first, local embeddings only to *propose* candidates, a human confirms. Every number is either read from a source and verified, or computed by code.

## Problem
In small companies and for interim / fractional CFOs, the expensive part of month-end close is not typing receipts. It is **reconciliation**: which payment belongs to which invoice, what is still open, which payment has no document. Today this is done in spreadsheets, or by uploading bank statements, invoices and wallet histories to cloud AI tools — the most sensitive data a company owns.

Companies that pay or get paid in USD₮ have an extra blind spot: wallet transfers live outside the bank account, so they are reconciled by hand or not at all. There is no open tool that matches on-chain stablecoin payments to invoices locally.

For developers there is no end-to-end reference that combines QVAC (OCR, structured output, embeddings) and WDK in one practical workflow.

## Solution
**Local Close** is a Node.js CLI (`local-close`) working on one local SQLite file per company:

1. **Ingest documents** — `ocr()` with `OCR_LATIN` reads receipts and invoices (JPG/PNG). `completion()` with `responseFormat: { type: 'json_schema' }` extracts `date, vendor, invoice_no, net, vat_rate, vat, gross, currency, due_date, iban_or_address, category, confidence`. A deterministic validator checks `net + vat = gross` (±0.01), VAT rate within a configured set, ISO date and ISO-4217 currency. Anything that fails is flagged `needs_review` with a reason — the tool never guesses a value.
2. **Ingest payments** — bank statements as CSV (column mapping file) and **USD₮ transfers via the WDK Indexer** (read-only, public on-chain data for addresses the user supplies), or a wallet CSV export for fully offline use. All payments are normalised into one table with fingerprints; re-importing a source **replaces** it instead of stacking amounts.
3. **Reconcile** — three tiers, every match with an audit trail:
   - **exact** (code only): same amount to the cent, same currency, date window, and invoice number / reference / IBAN / wallet address match → matched automatically. Also 1:n (one payment settles up to 5 invoices whose sum is exactly the payment).
   - **suggested** (AI proposes, human decides): for what is left, `embed()` ranks candidate documents by vendor, description and reference; amount and date checks are still done in code. The user confirms or rejects in `local-close review`. A suggestion never becomes a match on its own.
   - **unmatched**: listed as open items (open payables, open receivables, payments without document).
4. **Close report** — `close.md` + `close.json` for a period: matched, open items, `needs_review` documents and totals by category, all **computed by code**. `local-close ask "<question>"` answers questions with cited source files; the LLM phrases the answer, it never does arithmetic.

Design principle: **numbers are deterministic, words are AI.** This is what makes a small on-device model good enough for finance work.

### What touches the network
- Model download, once, via the QVAC registry.
- Optional `local-close ingest wallet --address …`: sends only the wallet addresses to the WDK Indexer and receives public on-chain transfers. **No document, amount or ledger data leaves the device.** Using a wallet CSV instead keeps the whole pipeline offline.

## Why this matters for the Tether ecosystem
- **QVAC + WDK in one real workflow:** OCR, structured-output LLM, embeddings and stablecoin payment data, each behind a thin adapter other developers can copy.
- **Stablecoins in the books:** businesses that use USD₮ need it reconciled like any bank account. Local Close removes that blocker without giving up privacy.
- **Honest benchmark:** a public, fully synthetic eval set (60 documents, 80 bank transactions, 30 USD₮ transfers, ground-truth matches). Published metrics: field-level extraction accuracy, `needs_review` rate, false-accept rate, **auto-match precision** (target: no false matches), auto-match coverage, suggestion hit rate in the top 3, seconds per document on a laptop CPU — plus a comparison against a single multimodal model (`SMOLVLM2_500M_MULTIMODAL_Q8_0`) for extraction.
- **Onboarding content:** tutorial "Build a private AI month-end close with QVAC and WDK", from `npm install` to a reconciled period.
- **Building in public:** X threads per milestone, tagging QVAC.

## Deliverables & milestones
| # | Deliverable | Acceptance criteria | Amount |
|---|---|---|---|
| M1 | Ingest: documents (OCR → JSON schema → validator), bank CSV, USD₮ transfers via WDK Indexer or CSV, one normalised SQLite store with replace/append | Sample set ingests with exit 0; every row valid or `needs_review` with reason; re-import does not double amounts; validator tests pass in CI; runs offline after model download (wallet via CSV) | 1,500 USD₮ |
| M2 | Reconciliation (exact / suggested / unmatched, 1:1 and 1:n), interactive review, audit trail; eval set + benchmark incl. VLM comparison | Zero false auto-matches on the eval set; `npm run eval` reproduces the published numbers; no suggestion becomes a match without confirmation | 1,500 USD₮ |
| M3 | Close report, `ask` with cited answers, tutorial, 5-minute quickstart, demo video, v1.0.0 | Report totals equal totals computed from ground truth; a person new to the project completes the quickstart on a fresh machine using the README only | 1,000 USD₮ |

Full acceptance tests: see `MILESTONES.md`.

## Out of scope for this grant (deliberately)
Moving funds or signing transactions (wallet access is read-only), tax logic or advice, country-specific accounting export formats, bank API connections, PDF rasterisation (documented as a pre-step with an external tool), mobile app, and the P2P features below.

## Roadmap: follow-up grants
Each step is a separate, fixed task and only starts after the previous one is accepted.

- **Grant 2 — Annual accounts & monthly close** (~2 weeks):
  - **Cash-basis income & expense statement** (Einnahmen-Ausgaben-Rechnung) for the fiscal year, built from reconciled payments; configurable category chart; VAT shown separately (net method) or included (gross method); private and non-operating flows (owner withdrawals, loans, transfers between own accounts, incl. own wallets) kept out of income and expenses.
  - **Monthly close as a workflow:** checklist per month (all payments reconciled or explained, no open `needs_review`, uncategorised = 0), then the period is **locked**. Corrections after locking are booked as adjustments in the next open month with an audit trail — closed months never change silently.
  - **Monthly reporting:** month-to-date (running month up to today, before close), closed month and year-to-date, each with prior-month and prior-year comparison, all computed by code.
  - **Booking routing — which business case goes where, deterministically:**
    1. *Business-case type first:* every payment is classified as income, expense, fixed-asset purchase, transfer between own accounts / wallets, owner withdrawal or contribution, financing (loan in / repayment) or tax payment — from structure, not text: matched document type (sales vs. purchase invoice), own-account list, known counterparties (lenders, tax office, owners). Only income and expense reach the statement.
    2. *Category second, by a fixed rule order:* manual assignment of the record → counterparty rule (IBAN / wallet address) → reference or text pattern → confirmed document category. The LLM may only *suggest* a category; until a human confirms, the record stays uncategorised and blocks the close. Two rules of equal rank with different results → `needs_review: rule_conflict`.
    3. *Plausibility checks in code:* direction vs. category (an outflow on an income category), VAT rate vs. category, amount far above the usual for that counterparty, duplicates, purchases above the low-value-asset threshold flagged as possible fixed assets, split bookings that must sum exactly to the payment.
    4. *Fixed assets:* simple asset register with straight-line depreciation, so asset purchases reach the statement as depreciation, not as one expense.
    5. *Foreign currency and USD₮:* converted to the reporting currency at the rate of the payment date from an imported rate file (e.g. ECB reference rates); the rate is stored per booking, never estimated.
    6. *Closing identity per account:* opening balance + all assigned flows = closing balance of the bank statement / wallet. Every payment is assigned exactly once; otherwise the month cannot be closed.
    7. *Traceability:* each booking stores rule (id + version) or confirming user and time. A rule change re-evaluates only open months and shows the affected bookings before it is applied; locked months stay unchanged.
  - **Measured, not claimed:** the eval set gets ground-truth business-case types and categories; published metrics are rule coverage, suggestion accuracy and wrong automatic bookings (target: zero).
  - The tool guarantees consistent, complete and traceable bookings; *whether* a cost is tax-deductible stays with the user and their tax advisor, who can review and export the rule set. Official tax forms (e.g. Anlage EÜR, E1a) stay out of scope; the category chart can be mapped to them by the user.
- **Grant 3 — Annual budget & FY forecast** (~2 weeks):
  - **Annual budget** per category and month, imported from CSV/XLSX or built from prior-year actuals; budget versions (original, revised) are kept side by side.
  - **Budget vs. actual** per month and YTD, absolute and %, computed by code.
  - **FY forecast:** closed months = actuals, open months = forecast. Deterministic methods per category: budget, run-rate (average of last n months), recurring items detected from reconciled payments (e.g. rent, salaries, subscriptions), or a manual value. Every forecast figure shows which method produced it.
  - **FY outlook vs. budget** and a monthly liquidity view (opening cash + forecast in/out + non-P&L flows such as VAT payments and loan repayments).
  - Scenarios (e.g. revenue −10 %) as parameters on top of the base forecast; the LLM explains the main drivers, it does not set the numbers.
- **Grant 4 — Shared mandates & group chat over P2P** (~4 weeks, incl. a security spike at the start and multi-device testing): a company file (mandate) is shared by a **whole team** — e.g. CFO, CEO, accountant / fiduciary, auditor, board members — over the Holepunch stack (Hyperswarm, multi-writer Autobase), end-to-end encrypted, with **no server in between**. Group threads attach to the numbers they are about (an open item, a budget line, a forecast month, a closed period). Invite-only membership with roles (owner, editor, commenter, read-only); removing a member rotates keys for all future content. Thread summaries are generated on-device by QVAC. Limits are documented openly: peer-discovery and relay nodes see IP addresses (not content), messages only sync while at least one member's device is online (a team can run its own always-on peer), removed members keep what they already received, and no technology stops a participant from copying content.

## Technical notes
- Runtime: Node.js with `@qvac/sdk` (the SDK starts its own Bare worker). Models are fetched once via the QVAC registry, then everything runs offline.
- Models (defaults, configurable): `OCR_LATIN`, a small instruct LLM (e.g. `QWEN3_600M_INST_Q4` or `LLAMA_3_2_1B_INST_Q4_0`, final choice from the eval), `GTE_LARGE_FP16` embeddings.
- Storage: one SQLite file per company; amounts stored as integer minor units (cents) to avoid floating-point errors. Vector index in-process, no server.
- Adapters: only `src/qvac.js` imports `@qvac/sdk`, only `src/wdk.js` talks to the WDK Indexer. SDK upgrades touch one file each. No API key is stored in the repository; CI uses recorded fixtures.
- All data in the repository is synthetic (generated documents, transactions and wallet transfers).

## About me
Rene Horvath — Founder of MultiBase IQ and Fractional CFO, based in Vienna. I build at the intersection of finance and AI, with one rule: every figure must come from a source document or be computed by code; AI explains, it never invents numbers. Local Close brings that rule to local AI and to stablecoin payments, so finance data never has to leave the device.

- **WDK in production:** MultiBase IQ (https://www.multibaseiq.com), a subscription product for corporate tax, payroll and residency analysis, ships a self-custodial in-browser wallet built with WDK (`@tetherto/wdk`, `@tetherto/wdk-wallet-evm`). Customers without a wallet create one or restore it from their 12/24-word seed; keys stay in their browser, never on a server. They pay USD₮ (or USDC) on Arbitrum One to the merchant address, the app waits for on-chain confirmation via a public Arbitrum node and then unlocks the paid package — no custody, no license server. Customers with MetaMask, Brave or Trust Wallet can pay via WalletConnect instead. Local Close builds on this hands-on WDK experience.
- **Finance OS — built and shipped:** a local-first finance suite for growing tech companies (Rust/Tauri desktop app for macOS, plus a public web demo), released as beta v0.1.0. Features:
  - **52-week cash forecast** from bank history, revenue plan, expense plan and special payments (CSV, XLSX, PDF), weekly liquidity, low point, runway and scenarios; bank actuals shown alongside.
  - **Import with review:** every import is staged, checked and confirmed before it counts; unclear rows are flagged `needs_review`; re-imports replace instead of stacking; bank rows are deduplicated by fingerprint; confirmed data lives in a local SQLite store.
  - **SaaS core metrics:** ARR, MRR, customers, ARPA, NRR, GRR, churn, LTV, CAC, payback, magic number, net burn, runway, Rule of 40 and the MRR bridge (new, expansion, contraction, churn), incl. direct import of Stripe subscription exports.
  - **Headcount planning:** teams, open roles, start dates and people cost against plan and cash.
  - **Board pack:** generated from metrics, cash and headcount, with plan vs. actual, risks and next actions; the board view computes nothing itself.
  - **Monthly close from the fiduciary:** structured import of the trustee's month-end report.
  - **Mandates as local folders:** one edition for interim CFOs managing several companies, one single-company edition for clients; no login, no mandatory cloud or bank API, German and English.
  - Product page: https://www.renehorvath.com/en/finance-os · live demo with a fictional SaaS company: https://finance-os-pro-demo.vercel.app/finance-os/demo/metrics/
- LinkedIn: https://www.linkedin.com/in/renehorvath/
- X (building in public): [@rjhorvath](https://x.com/rjhorvath)
- GitHub: [digiproducts](https://github.com/digiproducts)

## Disclaimer
The tool extracts, matches and organises information. It is not tax, legal or accounting advice.
