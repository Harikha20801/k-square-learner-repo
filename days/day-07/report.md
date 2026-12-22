# Day 7 field report: would a handler use it?

Written for the COO of Meridian Mutual and her claims team. They know claims well; they did not see the test.

## 1. Summary for the COO (4 to 6 lines)

Recommendation: **change — one more fix, then a pilot.** We built a three-screen claims prototype and had a senior handler (played by an AI chat, set up with her working rules) try it. The parts that protect her worked: the complete claim that waited longest came first, and she could not approve a claim with a missing document, nor push a Rs 1,45,000 claim through without the supervisor. But the AI repeated the customer's claimed amount as the bill amount and hid a Rs 14,650 difference on C-1204 — the exact mistake she fears, because the sign-off carries her name. We fix how the bill amount is read, re-run the same test, and then put it in front of two real handlers.

## 2. What we showed

- **Screen 1 — Claims inbox:** all ten claims in groups. Ready claims first by waiting time (C-1204, 21 hours, on top), then claims with a missing document, each labelled with the missing paper, then supervisor and decided claims below. A banner on every screen says: "Prototype: made-up claims, nothing is saved."

  ![Claims inbox, ready claims first with C-1204 on top](screenshots/1-inbox.png)

- **Screen 2 — AI summary:** the AI's one-line summary labelled "AI draft: please check", amount claimed and amount on bill side by side, the customer's documents underneath, and the points for the handler.

  ![C-1204 AI summary with the AI draft label and the side-by-side amount check](screenshots/2-ai-summary-c1204.png)

- **Screen 3 — Decision:** buttons only as the claim's status allows. C-1210 (repair estimate missing) had no Approve button at all; C-1204 (above Rs 1 lakh) showed "Approve and send to Supervisor"; C-1201 (Rs 38,500) the handler could approve alone; Reject and Send back both demand a reason.

  ![C-1204 decision screen with the supervisor rule applied](screenshots/3-decision-c1204.png)

This is only a prototype: no login, no database, and nothing is saved — refresh and everything resets.

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "The AI is flat-out wrong. It copied Rs 1,45,000 into 'Amount on bill'; the bill says NET PAYABLE Rs 1,30,350. A Rs 14,650 difference the system failed to highlight." | "Amount on bill" must be read from the bill text itself, never echoed from the amount claimed; any difference between the two is highlighted on screen. | Open C-1204, screen 2. Amount on bill shows Rs 1,30,350, and the Rs 14,650 difference vs the claim is highlighted. |
| "I would have to stop here, because there is no way to correct the bill amount on screen." | The handler can flag or correct a wrong AI amount without approving; the claim cannot move on while a mismatch is unexplained. | Open C-1204, screen 3. There is a way to flag the amount mismatch that records it without approving the claim. |
| "I have to scroll past the summary and the amount box to reach the waiting-period warning. The bill amount says 'not found', so I still chase the papers anyway." | Risk warnings (waiting period, missing bill) appear at the top of the summary, before anything else. | Open C-1208, screen 2. The waiting-period warning is visible without scrolling. |

## 4. One wrong AI answer

On C-1204 (Meena Pillai, emergency appendix surgery, Rs 1,45,000 claimed) the AI filled "Amount on bill" with Rs 1,45,000 — it echoed the claimed amount, and the screen even showed a green "Amounts match" check beside it. The hospital bill on the same screen says otherwise: surgery package Rs 98,000 + room Rs 16,000 + medicines Rs 7,450 + investigations Rs 8,900 = **NET PAYABLE Rs 1,30,350**. A Rs 14,650 difference was shown to the handler as a match. The real version will read the bill amount from the bill text, show the line it came from ("NET PAYABLE"), highlight any difference with the amount claimed, and let the handler correct or flag it before any approval. The AI never fills in a number it cannot point to in the bill.

![The same screen, scrolled down: the bill text says NET PAYABLE Rs 1,30,350 while the amount check above said the amounts match](screenshots/4-bill-text-c1204.png)

## 5. The outcome statement

Reduce the average time to decide a claim with no missing documents from **193 minutes to 135 minutes** for Meridian Mutual's claims handlers by **31 March 2027**, without approving any claim while a document is missing and without increasing payment errors.

The 135 comes from today's 193, minus 17 minutes of retyping, minus about 41 minutes of supervisor round-trip on claims of Rs 1 lakh or less (about 49 minutes on 131 of the 156 claims).

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** It built exactly what the brief said, and put "Points for the handler" below the summary and the amount box — so on C-1208 the waiting-period warning, the one thing that could sink a Rs 3,40,000 claim, needed scrolling to find. I caught it during the handler test: the AI handler playing Sunita opened C-1208, had to scroll to reach the warning, and called it out. The lesson: an omission in my brief became an omission in the app, and only a user test — not my own clicking, since I already knew the screens — exposed it.
- **The change request that worked best, word for word:** "On screen 2 (AI summary), make one change: the 'Amount on bill' figure must not just repeat the AI answer. Read it from the claim's own bill text in the documents — find the line starting with 'NET PAYABLE' (or 'TOTAL' / 'GRAND TOTAL') and use that number, showing the source line in small text under the amount. For C-1204 this must show Rs 1,30,350 with 'NET PAYABLE' as the source. When the amount claimed and the amount on bill differ, highlight both numbers and show the difference (e.g. 'Rs 14,650 difference — check before approving'). If no bill amount line is found, keep showing 'not found'. Do not change data/claims.ts, and do not touch any other screen."
