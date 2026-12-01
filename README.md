# Local Close

Private, local-first month-end close on [QVAC](https://docs.qvac.tether.io/) and WDK.
Documents, bank statements and USD₮ wallet transfers in — reconciled ledger and close report out. OCR, extraction, matching and search run entirely on your device.

> Status: proposal stage. See `PROPOSAL.md`, `MILESTONES.md`, `ARCHITECTURE.md`.

## What it will do
- Read receipts and invoices offline (QVAC OCR) and extract structured fields with a local LLM constrained by a JSON schema.
- Import bank statements (CSV) and USD₮ wallet transfers (WDK Indexer, read-only, or CSV).
- Check every number with deterministic code; flag instead of guess.
- Reconcile documents against payments: exact rules first, local embeddings only to suggest candidates, you confirm.
- Produce a close report (open items, payments without document, totals by category) and answer questions with cited sources.

## Principle
Numbers are deterministic, words are AI.

## Roadmap
- Grant 2: cash-basis income & expense statement for the fiscal year, monthly close with period lock, monthly reporting with variance commentary.
- Grant 3: annual budget, budget vs. actual, FY forecast (actuals + forecast) and monthly liquidity view.
- Grant 4: share a mandate with a whole team (CFO, CEO, accountant, auditor, board) over P2P, end-to-end encrypted, with group threads attached to the numbers — no server.
- Grant 5: delegated inference to a machine of your own team.

## License
Apache-2.0

Not tax, legal or accounting advice.
