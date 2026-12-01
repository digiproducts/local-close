# Local Close

Private, local-first finance back office on [QVAC](https://docs.qvac.tether.io/), WDK and Pears.
Documents, bank statements and USD₮ wallet transfers in — reconciled books, annual accounts, budget and forecast out, shared with your team peer-to-peer. OCR, extraction, matching and search run entirely on your devices.

> Status: proposal stage. See `PROPOSAL.md`, `MILESTONES.md`, `ARCHITECTURE.md`.

## What it will do
- **Reconcile (M1):** read receipts and invoices offline (QVAC OCR + local LLM with a JSON schema), import bank statements and USD₮ wallet transfers (WDK, read-only), check every number in code, match documents to payments — exact rules first, local embeddings only to suggest, you confirm.
- **Annual accounts & monthly close (M2):** cash-basis income & expense statement, deterministic booking routing, asset register, FX at payment-date rate, monthly close with period lock, MTD / monthly / YTD reports.
- **Budget & FY forecast (M3):** annual budget with versions, budget vs. actual, FY forecast with the method shown per figure, liquidity view, scenarios.
- **Team sharing (M4):** share the company file with your whole finance team over P2P, end-to-end encrypted, with group threads attached to the numbers — no server.

## Principle
Numbers are deterministic, words are AI.

## License
Apache-2.0

Not tax, legal or accounting advice.
