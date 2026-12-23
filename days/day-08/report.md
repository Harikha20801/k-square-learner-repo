# Day 8 field report: Meridian's systems

Written for the COO. Every fact below comes from a command we ran today or from Farhan's IT guide — the command is named where it matters.

## 1. Summary for the COO

We spent the day connecting our program to the four systems behind the claims team, and it can now pull one claim onto one page in about a second — the check that takes Sunita about 14 minutes by hand. The systems hold everything we need. But Farhan's IT guide, last updated March 2022, no longer matches reality in three places: the money unit in the finance file, a policy start date, and how many calls PolicyMaster allows. The one thing to know before we build: **a copy of a fact in one system is not the fact itself** — every number that decides money must be read from the one system that owns it, and our program must expect the old policy system to say no, because its real limits are far lower than documented.

## 2. The four systems, in one line each

- **ClaimDesk** (web API, answers in JSON): every claim and its live status — the trusted source for claims.
- **CustomerHub** (web API, JSON): customer names, cities and phones — trusted for contact details, but its copy of the policy start date can be years wrong.
- **PolicyMaster** (old-style service, answers in XML, each call takes ~1 second): every policy and exactly what it covers — the trusted source for policies.
- **Finance file** (CSV dropped nightly at 2 am by FinPay, one day behind): the premiums actually received, with receipt numbers — the trusted source for money received; amounts are stored in paise.

## 3. The three mismatches, and why they matter for claims

**1. The finance file stores money in paise, not rupees.** The guide says the `amount` column is "in rupees (for example 14800)". We ran `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` and saw `1845000` for a premium whose receipt FP-88103 is Rs 18,450 — so the file is in paise (100ths of a rupee, the smallest unit, which is how payment systems avoid rounding errors). Our first version trusted the guide and would have shown every premium 100× too big — Rs 18,45,000 on a page for a Rs 5,00,000 cover.

**2. CustomerHub's policy start date is wrong for at least one policy.** The guide says IT keeps CustomerHub's copy of the start date up to date, "so the two systems always show the same start date". We ran `python3 pull_claim.py C-1208` and got two different answers for the same policy (MM-POL-28807): CustomerHub says the policy started 2021-10-01, PolicyMaster says 01/10/2026, and the finance file shows the premium paid on 01/10/2026 — supporting PolicyMaster. It looks like a year typo in the copy. It matters because this single date decides whether Sneha's Rs 3,40,000 knee replacement is covered (see section 4).

**3. PolicyMaster allows about 10 calls a minute, not 60.** The guide says "60 calls per minute for all users together". We ran `python3 check_limit.py` — 15 read-only calls in a row — twice, one minute apart. Both times the first 10 calls were answered and calls 11–15 were refused with HTTP 429 ("TOO MANY CALLS. TRY LATER."). So the real budget is ~10 a minute, six times lower than documented. With 25 handlers, a program that trusts the guide hits the wall in the first seconds of a busy Monday — and PolicyMaster also serves the branch offices, who would feel it too.

## 4. Trusted sources

For the policy start date we trust **PolicyMaster**. Two reasons: the guide itself names PolicyMaster the trusted source for "policies and what they cover", while CustomerHub is trusted only for customer contact details and holds a copy; and the finance file independently agrees with PolicyMaster (the premium for MM-POL-28807 was paid on 01/10/2026).

If a handler had read C-1208 from CustomerHub: the policy would look five years old, Sneha's surgery (20 Nov 2026) would look safely past the 24-month waiting period for joint replacement, and she would approve a **Rs 3,40,000 claim the policy does not cover yet**. With the true start date (1 Oct 2026), the surgery is seven weeks in, and the claim should be declined.

One honest note: our own policy check printed "OK, the claim can go to assessment" for C-1208 — and that verdict is wrong. The check looks at claim status, policy status and premium payment, but not yet at the waiting period against the incident date, or at who is listed as covered. That is the next thing we would build.

## 5. What we still need from IT

Only one thing right now: **read-only API access to the four systems for two weeks, until 6 January 2027**. We have written to Farhan asking him to confirm three small facts — that the finance file is in paise, that PolicyMaster is the trusted start date, and that the real PolicyMaster limit is ~10 calls a minute — and we sent him our test scripts, which only read, never change anything. Tomorrow we make the program survive the 429 refusals (wait and retry) and cache PolicyMaster's answers so it needs fewer calls in the first place.
