# X content plan — "Finance × AI" (build in public)

Rules: English. Real numbers from the eval only. Information, not tax or investment advice. Tag @qvac where it is about QVAC; tag @paoloardoino only on announcement and release.

## Week 0 — before/at submission
- **Announcement:** "I'm building an open-source bookkeeping assistant that never touches the cloud. Receipts in, ledger out, all on my laptop. Built on @qvac. Applying for a Tether dev grant — building in public from today." + architecture image.
- **Opinion post:** "Your receipts contain your address, your IBAN and your spending habits. Why are we uploading them to AI servers?"

## Week 1–2 — M1
- **Thread:** "Why I never let the LLM do the math" — LLM reads, code checks. Show one receipt where the model misread a number and the validator caught it.
- **Short demo GIF:** folder of receipts → `ledger.csv` in the terminal.
- **Learning post:** JSON-schema output on a 600M model — what worked, what didn't.

## Week 3 — M2
- **Benchmark thread:** accuracy per field on 40 receipts, false-accept rate, seconds per receipt on a laptop CPU. OCR+LLM pipeline vs one small vision model. Honest about failures.
- **Demo:** `ask "What did I spend on software in Q3?"` → answer with cited receipts.

## Week 4 — M3 / release
- **Release thread:** repo link, tutorial link, benchmark table, 2-min video. Tag @qvac, @paoloardoino.
- **"How to start" post:** 5 lines to run it yourself.

## Recurring formats (after release)
- **Cloud AI vs local AI for your finance data** — privacy, cost, speed; one comparison per post.
- **Controller's take on AI hype** — what AI can and cannot do in finance, with numbers.
- **Local AI finance tool of the week** — short review of other on-device tools.
- **Follow-up builds:** each next grant task (e.g. USD₮ wallet reconciliation with WDK) is announced and built the same way.
