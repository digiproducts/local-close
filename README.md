# Offline Books

Private, local-first AI bookkeeping on [QVAC](https://docs.qvac.tether.io/).
Receipts in, ledger out — OCR, extraction and search run entirely on your device.

> Status: proposal stage. See `PROPOSAL.md`, `MILESTONES.md`, `ARCHITECTURE.md`.

## What it will do
- Read receipt images offline (QVAC OCR).
- Extract structured rows with a local LLM constrained by a JSON schema.
- Check every number with deterministic code; flag instead of guess.
- Answer questions about your spending with local embeddings, citing source receipts.
- Export `ledger.csv` + a review report.

## Principle
Numbers are deterministic, words are AI.

## Possible follow-up tasks
- USD₮ wallet reconciliation: match self-custodial WDK wallet transactions to receipts, offline.
- PDF input (built-in rasterisation).
- Expo mobile app: scan receipts with the phone camera, process on-device.
- Accounting export formats.

## License
Apache-2.0

Not tax, legal or accounting advice.
