# Feedback log: what the handler taught us

One row for each stop, surprise or correction. Write it in the handler's own words first, then turn it into a rule.

**Handler played by:** an AI chat, using the handler card   **Version tested:** my own

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| Example | C-1210, decision | "It lets me approve without an estimate?" | While a document is missing, no one can approve | Open C-1210, go to the decision screen. There is no Approve button |
| 1 | C-1204, AI summary | "The AI is flat-out wrong. It copied Rs 1,45,000 into 'Amount on bill'; the bill says NET PAYABLE Rs 1,30,350. A Rs 14,650 difference the system failed to highlight. If I had trusted the side-by-side box, my name would be on an overpayment." | "Amount on bill" must be read from the bill document itself, never echoed from the amount claimed; any difference between the two is highlighted on screen. | Open C-1204, screen 2. Amount on bill shows Rs 1,30,350, and the Rs 14,650 difference vs the claim is highlighted. |
| 2 | C-1204, decision | "I would have to stop here, because there is no way to correct the bill amount on screen." | The handler can flag or correct a wrong AI amount without approving; the claim cannot move on while an unexplained mismatch is open. | Open C-1204, screen 3. There is a way to flag the amount mismatch that records it without approving the claim. |
| 3 | C-1208, AI summary | "I have to scroll past the summary and the amount box to reach the waiting-period warning. The bill amount says 'not found', so I still chase the papers anyway." | Risk warnings (waiting period, missing bill) appear at the top of the summary, before anything else. | Open C-1208, screen 2. The waiting-period warning is visible without scrolling. |
| 4 | C-1210, decision (check passed) | "There is no Approve button at all. I would click 'Ask customer for the missing document'. I am glad the system blocked approval here." | Confirms rule 3 already works: while a paper is missing, nobody approves. | Open C-1210, screen 3. No Approve button; only the two document buttons. |

**The wrong AI answer she found, and what the real version will do about it:**
On C-1204 the AI put Rs 1,45,000 — the claimed amount — into "Amount on bill". The bill's own text says NET PAYABLE Rs 1,30,350, a Rs 14,650 difference shown to her as a match. The real version will read the bill amount from the bill text and show the line it came from ("NET PAYABLE"), highlight any difference with the amount claimed, and let the handler correct or flag it before any approval. The AI never fills in a number it cannot point to in the bill.

**The one change I made (Job D), and the result of my test case:**
Made the Build tool read "Amount on bill" from the bill text with the source line shown, and highlight any difference with the amount claimed. Test case: opened C-1204 on screen 2 — it shows Rs 1,30,350 from "NET PAYABLE" with the Rs 14,650 difference highlighted. Passed / Failed (say which, and what you saw).
