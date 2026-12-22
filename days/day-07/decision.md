# Decision: commit, change or stop

Write this for the COO. She has five minutes. Start with the answer.

1. **My recommendation (one word: commit, change or stop), and the reason in one sentence:**

   **Change.** The flow and its guardrails work, but the AI repeated the customer's claimed amount as the bill amount and hid a Rs 14,650 difference — we fix how that number is read, re-run the same test case, and then commit to a pilot with two real handlers.

2. **What the handler showed us:** two things that worked, and the one that must change first.

   - **Worked:** She went straight to C-1204 — the complete claim that waited longest was on top, exactly the order she uses today.
   - **Worked:** The guardrails held — no Approve button on C-1210 (estimate missing), and C-1204 (Rs 1,45,000) could only go to the supervisor, never straight to Approved.
   - **Must change first:** The AI put Rs 1,45,000 in "Amount on bill" when the bill says Rs 1,30,350, and she had no way to flag it — her name would be on the overpayment.

3. **Three checks before we spend money** (answer each in one line, or write who you would ask)

   - **Is faster claims handling a top-5 priority?** Ask the COO directly where it sits in her list — if it is not there, this stays an experiment, not a programme.
   - **Can the COO approve what we need?** She can approve a pilot; changing who signs (a handler approving claims up to Rs 1 lakh without the supervisor) needs the head of claims and risk/compliance.
   - **Are we fixing the real bottleneck?** Partly — of 193 minutes for a clean claim, about 58 are retyping (17) plus supervisor waiting (about 41 on average; 49 on 131 of 156 claims). The prototype attacks those, but we should check where the remaining 135 minutes go before scaling.

4. **The outcome statement.** Fill in: *Reduce* ____ *from* ____ *to* ____ *for* ____ *by* ____ *, without* ____.

   Reduce the average time to decide a claim with no missing documents **from 193 minutes to 135 minutes for Meridian Mutual's claims handlers by 31 March 2027, without approving any claim while a document is missing and without increasing payment errors.**

   Help with the numbers, from your Day 6 log, for claims without missing documents:
   - Today: 193 minutes.
   - No retyping: 17 minutes less.
   - No supervisor on claims of Rs 1 lakh or less: about 41 minutes less on average (about 49 minutes on 131 of the 156 claims).
   - 193 - 17 - 41 = about **135 minutes**. A careful promise leaves a little room.

5. **What the first real version must do:** three rules from your feedback log (one if you are short of time).

   - "Amount on bill" is read from the bill text and shows the line it came from; any difference with the amount claimed is highlighted.
   - The handler can flag or correct a wrong amount without approving; the claim cannot move on while a mismatch is unexplained.
   - Risk warnings (waiting period, missing bill) sit at the top of the summary, before anything else.

6. **What is not built yet:** what the prototype only pretends to do.

   No files are uploaded or saved ("Document received" only flips a status); the AI answers are pre-written, not read from real documents; Finance payments do not exist; the supervisor has no screen of his own; nothing persists — refresh and it all resets; no audit log, no notifications, and no policy-system checks (waiting period, cover).
