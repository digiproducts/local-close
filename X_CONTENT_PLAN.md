# X content plan — "Finance × AI" (build in public)

Rules: English. Real numbers from the eval only. Information, not tax or investment advice. Tag @qvac where it is about QVAC; tag @paoloardoino only on announcement and release. All screenshots use synthetic data.

## On grant acceptance — nothing is posted before
- **Announcement:** "Tether is funding my open-source month-end close that never touches the cloud. Receipts, bank statements and USD₮ wallet transfers in — reconciled books out, all on my laptop. Built on @qvac and WDK. Building in public from today." + architecture image + repo link. Tag @qvac, @paoloardoino.
- **Background post:** "WDK isn't new to me: MultiBase IQ already lets customers create a self-custodial wallet in the browser and unlock their package with USD₮ — no custody, no license server. Finance OS is my local-first finance suite. Local Close brings both together."
- **Opinion post:** "Your bank statements and invoices show every customer, supplier and salary you have. Why are we uploading them to AI servers?"
- **Problem post:** "Companies that get paid in USD₮ have a blind spot: wallet transfers never reach the books. Here's how I'm fixing that — locally."

## Week 1 after contract — M1 (ingest)
- **Thread:** "Why I never let the LLM do the math" — LLM reads, code checks. Show one invoice where the model misread a number and the validator caught it.
- **Short demo GIF:** folder of receipts + bank CSV + wallet transfers → one normalised store in the terminal.
- **Learning post:** JSON-schema output on a small on-device model — what worked, what didn't.
- **Lesson post:** "Re-import must replace, not add" — the bug every finance tool has once, and how fingerprints prevent it.

## Week 2 after contract — M2 (reconciliation + benchmark)
- **Thread:** "AI proposes, code checks, a human decides" — the three matching tiers (exact, suggested, unmatched) with one example each.
- **Demo:** a USD₮ payment matched to its invoice, with the audit trail showing why.
- **Benchmark thread:** extraction accuracy per field, false-accept rate, auto-match precision and coverage, suggestion hit rate, seconds per document on a laptop CPU. OCR+LLM pipeline vs one small vision model. Honest about failures.

## End of week 2 — M3 / release
- **Demo:** `local-close report --period …` → close report with open items, then `ask` with cited sources.
- **Release thread:** repo link, tutorial link, benchmark table, 2-min video. Tag @qvac, @paoloardoino.
- **"How to start" post:** 5 lines to run it yourself.

## Recurring formats (after release)
- **Cloud AI vs local AI for your finance data** — privacy, cost, speed; one comparison per post.
- **Controller's take on AI hype** — what AI can and cannot do in finance, with numbers.
- **Stablecoins in the books** — practical questions (FX rate at payment date, own-wallet transfers, reconciliation) answered with the tool.
- **Local AI finance tool of the week** — short review of other on-device tools.

## Follow-up grants — announced and built the same way
- **Grant 2 — Annual accounts & monthly close:** posts on deterministic booking routing ("which business case goes where"), the closing identity per account, period locks, month-to-date reporting.
- **Grant 3 — Annual budget & FY forecast:** budget vs. actual, FY forecast where every figure shows its method, liquidity view.
- **Grant 4 — Shared mandates & group chat over P2P:** a whole finance team discussing the numbers end-to-end encrypted, no server — including an honest post on what P2P does and does not protect.
