# Grant Proposal: Local Close — a private, local-first finance back office on QVAC, WDK and Pears

> Category: Applications built on Tether's open stack (QVAC + WDK + Pears/Holepunch) + Documentation / onboarding
> Requested amount: **4,000 USD₮** in total, paid per milestone (4 × 1,000 USD₮) on acceptance
> Duration: ~2 months (8 weeks) after contract, four milestones
> License: Apache-2.0 (same as `@qvac/sdk`)
> Target SDKs: `@qvac/sdk` 0.25.x, `@tetherto/wdk-indexer-http`, `hyperswarm` + `autobase` (all pinned; upgrades documented)

## One-line summary
An open-source finance back office for small companies and fractional CFOs that runs **entirely on the user's devices**: it reads receipts and invoices with QVAC OCR and a local LLM, imports bank statements and **USD₮ wallet transfers (WDK)**, reconciles documents against payments, produces the **annual income & expense statement with locked monthly closes**, the **annual budget and FY forecast**, and lets the **whole finance team discuss the numbers peer-to-peer, end-to-end encrypted, without a server**. Every number is either read from a source and verified, or computed by code.

## Problem
Small companies and interim / fractional CFOs run month-end close, annual accounts, budgets and forecasts in spreadsheets, or upload bank statements, invoices and wallet histories to cloud AI and accounting tools — the most sensitive data a company owns. The discussion about those numbers then happens in e-mail and chat apps, so the figures leave the company a second time.

The expensive part is not typing receipts. It is **reconciliation** (which payment belongs to which invoice, what is open), **routing every business case to the right place** in the books, and keeping **budget, actuals and forecast** consistent month after month.

Companies that pay or get paid in USD₮ have an extra blind spot: wallet transfers live outside the bank account, so they are reconciled by hand or not at all. There is no open tool that brings on-chain stablecoin payments into the books locally.

For developers there is no end-to-end reference that combines QVAC (OCR, structured output, embeddings), WDK and the Holepunch P2P stack in one practical application.

## Solution
**Local Close** is a Node.js CLI (`local-close`) with a local web UI on `localhost`, working on one local SQLite file per company. Four modules, built in four milestones:

### A — Month-end reconciliation (M1)
1. **Ingest documents** — `ocr()` with `OCR_LATIN` reads receipts and invoices (JPG/PNG). `completion()` with `responseFormat: { type: 'json_schema' }` extracts `date, vendor, invoice_no, net, vat_rate, vat, gross, currency, due_date, iban_or_address, category, confidence`. A deterministic validator checks `net + vat = gross` (±0.01), VAT rate within a configured set, ISO date and ISO-4217 currency. Anything that fails is flagged `needs_review` with a reason — the tool never guesses a value.
2. **Ingest payments** — bank statements as CSV (column mapping file) and **USD₮ transfers via the WDK Indexer** (read-only, public on-chain data for addresses the user supplies), or a wallet CSV export for fully offline use. All payments are normalised into one table with fingerprints; re-importing a source **replaces** it instead of stacking amounts.
3. **Reconcile** — three tiers, every match with an audit trail:
   - **exact** (code only): same amount to the cent, same currency, date window, and invoice number / reference / IBAN / wallet address match → matched automatically. Also 1:n (one payment settles up to 5 invoices whose sum is exactly the payment).
   - **suggested** (AI proposes, human decides): for what is left, `embed()` ranks candidate documents by vendor, description and reference; amount and date checks are still done in code. The user confirms or rejects. A suggestion never becomes a match on its own.
   - **unmatched**: listed as open items (open payables, open receivables, payments without document).
4. **Period report and questions** — open items, `needs_review` documents and totals by category, all **computed by code**. `local-close ask "<question>"` answers with cited sources; the LLM phrases the answer, it never does arithmetic.

### B — Annual accounts & monthly close (M2)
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

### C — Annual budget & FY forecast (M3)
- **Annual budget** per category and month, imported from CSV/XLSX or built from prior-year actuals; budget versions (original, revised) are kept side by side.
- **Budget vs. actual** per month and YTD, absolute and %, computed by code.
- **FY forecast:** closed months = actuals, open months = forecast. Deterministic methods per category: budget, run-rate (average of last n months), recurring items detected from reconciled payments (e.g. rent, salaries, subscriptions), or a manual value. Every forecast figure shows which method produced it.
- **FY outlook vs. budget** and a monthly liquidity view (opening cash + forecast in/out + non-P&L flows such as VAT payments and loan repayments).
- **Scenarios** (e.g. revenue −10 %) as parameters on top of the base forecast; the LLM explains the main drivers, it does not set the numbers.

### D — Team sharing & group chat over P2P (M4)
- A company file is shared by a **whole team** — e.g. CFO, CEO, accountant / fiduciary, auditor, board members — over the Holepunch stack (Hyperswarm for discovery and NAT traversal, multi-writer Autobase for the shared data), **end-to-end encrypted, with no server in between**.
- **Group threads attached to the numbers** they are about: an open item, a booking, a budget line, a forecast month, a closed period.
- **Invite-only membership with roles** (owner, editor, commenter, read-only); only owners invite or remove. Removing a member rotates keys for all future content; content is also encrypted at rest.
- **Thread summaries on-device** with QVAC; nothing is sent out.
- **Limits, documented openly:** peer-discovery and relay nodes see IP addresses (not content); messages only sync while at least one member's device is online (a team can run its own always-on peer); removed members keep what they already received; a deleted message is hidden, not erased from devices that already have it; no technology stops a participant from copying content.
- A short security spike at the start of M4 validates group encryption and key rotation on Autobase before the feature is built on it.

Design principle across all modules: **numbers are deterministic, words are AI.** This is what makes small on-device models good enough for finance work.

### What touches the network
- Model download, once, via the QVAC registry.
- Optional wallet sync: sends only wallet addresses to the WDK Indexer and receives public on-chain transfers. **No document, amount or ledger data leaves the device.** A wallet CSV keeps the pipeline fully offline.
- Optional team sharing (module D): encrypted peer-to-peer connections between the members' own devices; discovery and relay nodes see IP addresses only.

## Why this matters for the Tether ecosystem
- **QVAC + WDK + Pears in one real application:** OCR, structured-output LLM, embeddings, stablecoin payment data and P2P collaboration, each behind a thin adapter other developers can copy.
- **Stablecoins in the books:** businesses that use USD₮ need it reconciled, booked and forecast like any bank account. Local Close removes that blocker without giving up privacy.
- **Private collaboration on sensitive numbers:** a concrete, non-chat use case for Holepunch — a finance team working on the same books without a server.
- **Honest benchmark:** a public, fully synthetic eval set (60 documents, 80 bank transactions, 30 USD₮ transfers, ground-truth matches, business-case types and categories). Published metrics: field-level extraction accuracy, `needs_review` rate, false-accept rate, **auto-match precision** (target: no false matches), auto-match coverage, suggestion hit rate in the top 3, wrong automatic bookings (target: zero), seconds per document on a laptop CPU — plus a comparison against a single multimodal model (`SMOLVLM2_500M_MULTIMODAL_Q8_0`) for extraction.
- **Onboarding content:** tutorial "Build a private AI finance back office with QVAC, WDK and Pears", from `npm install` to a closed, budgeted and shared fiscal year.
- **Building in public:** X threads per milestone, tagging QVAC.

## Deliverables, milestones & payments
| # | Weeks | Deliverable | Acceptance criteria | Payment |
|---|---|---|---|---|
| M1 | 1–2 | Module A: ingest (documents, bank CSV, USD₮ via WDK), reconciliation with audit trail, period report, `ask`; eval set + benchmark incl. VLM comparison | Every row valid or `needs_review` with reason; re-import does not double amounts; zero false auto-matches on the eval set; `npm run eval` reproduces the published numbers; runs offline after model download | 1,000 USD₮ |
| M2 | 3–4 | Module B: income & expense statement, deterministic booking routing, asset register, FX, closing identity, monthly close with period lock, MTD / monthly / YTD reports | Statement totals equal ground truth; zero wrong automatic bookings on the eval set; a locked month cannot change; a month with unassigned payments cannot be closed | 1,000 USD₮ |
| M3 | 5–6 | Module C: annual budget with versions, budget vs. actual, FY forecast with method per figure, liquidity view, scenarios | Budget vs. actual and forecast totals equal a code-computed check; every forecast figure names its method; scenarios never change actuals | 1,000 USD₮ |
| M4 | 7–8 | Module D: P2P team sharing with roles, encrypted group threads on numbers, key rotation, on-device summaries; local web UI; tutorial, quickstart, demo video, v1.0.0 | Three devices on different networks share a company file and a thread with no server; a removed member cannot read new content; a newcomer completes the quickstart on a fresh machine | 1,000 USD₮ |

Full acceptance tests: see `MILESTONES.md`.

## Out of scope (deliberately)
Moving funds or signing transactions (wallet access is read-only), tax advice and official tax forms, country-specific accounting export formats, bank API connections, PDF rasterisation (documented as a pre-step with an external tool), mobile app.

## Technical notes
- Runtime: Node.js with `@qvac/sdk` (the SDK starts its own Bare worker). Models are fetched once via the QVAC registry, then everything runs offline.
- Models (defaults, configurable): `OCR_LATIN`, a small instruct LLM (e.g. `QWEN3_600M_INST_Q4` or `LLAMA_3_2_1B_INST_Q4_0`, final choice from the eval), `GTE_LARGE_FP16` embeddings.
- Storage: one SQLite file per company; amounts stored as integer minor units (cents) to avoid floating-point errors. Vector index in-process, no server.
- Adapters: only `src/qvac.js` imports `@qvac/sdk`, only `src/wdk.js` talks to the WDK Indexer, only `src/p2p.js` uses Hyperswarm / Autobase. SDK upgrades touch one file each. No API key is stored in the repository; CI uses recorded fixtures.
- UI: a local web UI served on `localhost` by the CLI; no external hosting.
- All data in the repository is synthetic (generated documents, transactions and wallet transfers).

## About me
Rene Horvath — Founder of MultiBase IQ and Fractional CFO, based in Vienna. I build at the intersection of finance and AI, with one rule: every figure must come from a source document or be computed by code; AI explains, it never invents numbers. Local Close brings that rule to local AI, stablecoin payments and peer-to-peer collaboration, so finance data never has to leave the team's devices.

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
The tool extracts, matches, books, plans and organises information. It is not tax, legal or accounting advice.
