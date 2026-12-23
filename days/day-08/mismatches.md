# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** the `amount` column in the finance CSV is "the premium received, in rupees (for example 14800)".
- **What I saw (and the command):** `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` returns `MM-POL-23310,2026-27,1845000,10/06/2026,FP-88103`. After our fix (dividing by 100) the program shows **Rs 18,450**, which matches the receipt — so the file actually stores the amount in **paise**, not rupees.
- **What would go wrong if we trusted the guide:** every premium would print 100x too big (Rs 18,45,000 instead of Rs 18,450). The "premium bigger than sum insured?" warning would fire on every claim, and a handler reading the page could believe Rs 18.45 lakh was paid for a Rs 5 lakh cover.

## Mismatch 2

- **System:** CustomerHub (the CRM) — its `policy_start` field, which per the guide is a copy of PolicyMaster's start date
- **The guide says:** the copy "is taken from PolicyMaster, and IT keeps it up to date, so the two systems always show the same start date. You can read it from either one."
- **What I saw (and the command):** `python3 pull_claim.py C-1208` prints two "Policy start" lines that disagree for the same policy (MM-POL-28807): CustomerHub says `2021-10-01`, PolicyMaster says `01/10/2026` — five years apart. The finance file supports PolicyMaster: the premium for the policy year was paid on 01/10/2026, the date PolicyMaster gives.
- **What would go wrong if we trusted the guide:** the guide names PolicyMaster the trusted source for policies; CustomerHub is trusted only for contact details, and its policy start is just a copy. For Sneha's knee replacement (incident 20/11/2026) the policy has a 24-month waiting period for joint replacement. A handler who read the start date from CustomerHub would believe the policy began in 2021, conclude the waiting period passed, and approve a claim that is not covered yet. Cost to Meridian: Rs 3,40,000.

## Mismatch 3

- **System:** PolicyMaster — the call limit
- **The guide says:** "Call limit: 60 calls per minute for all users together. Please do not go over it: PolicyMaster also serves the branch offices."
- **What I saw (and the command):** `python3 check_limit.py`, run twice with a one-minute gap for a clean count. Both times: the first **10** calls were answered (each taking ~1 s), and calls 11 to 15 were refused with HTTP 429 "TOO MANY CALLS. TRY LATER." So the real limit is about **10 calls per minute**, six times lower than documented.
- **What would go wrong if we trusted the guide:** our program makes one call per claim; 25 handlers using it would need ~25 calls a minute — far over the real limit of 10. On a busy Monday morning refusals would start almost immediately, every pull_claim run would die with "The system said no (429)", and our traffic would also crowd out the branch offices that share the same limit. The program must expect 429s, wait and retry — and cache answers so it needs fewer calls.
