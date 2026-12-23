# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

- **What it holds:** every claim: claim id, customer id, policy number, type, amount claimed, incident date, date received, and status.
- **Trusted source for:** claims and their status.
- **Owner (who says yes to access):** Claims Operations (technical contact: IT team).
- **How we connect (ladder step and how):** Step 1, official API: a web API that answers in JSON — `GET /claims` lists ids, `GET /claims/{claim_id}` gives one claim.
- **How fresh is the data:** live. Handlers update the status by hand in ClaimDesk, so it changes during the day (we saw "Documents incomplete" on C-1202 while other claims were "Ready for assessment").
- **Does the IT guide match what you saw?** Yes. Every field the guide lists came back in the JSON, and the statuses behave as described.
- **Exit plan:** if the API changes or stops, ask IT for a read-only database copy (ladder step 2). Keep our field names in one place so we can re-point quickly.

## CustomerHub

- **What it holds:** customers: customer id, name, city, phone, the date they became a customer, and their policies — including a `policy_start` copy for each policy.
- **Trusted source for:** customer contact details only.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1, official API: `GET /customers/{customer_id}`, answers in JSON.
- **How fresh is the data:** live for contact details. But the `policy_start` copy is only as fresh as IT's update job — on C-1208 it said 2021 where PolicyMaster says 2026, so the copy can be years wrong.
- **Does the IT guide match what you saw?** Mostly. The fields match, but the guide's promise that "the two systems always show the same start date" is false (Mismatch 2).
- **Exit plan:** for policy dates, never use this copy — go to PolicyMaster. For contact details, if the CRM changes, ask Sales and Service for a database copy.

## PolicyMaster

- **What it holds:** every policy: holder, product, status, start date, sum insured, members covered, and waiting periods. Answers in XML; dates written DD/MM/YYYY.
- **Trusted source for:** policies and what they cover — status, start date, sum insured, members, waiting periods.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer, the only person who knows this system well.
- **How we connect (ladder step and how):** Step 1, but old-style: `GET /policy?no={policy_no}`, answers in XML. Each call takes about 1 second. Real limit ~10 calls per minute, not the 60 the guide claims (Mismatch 3). Do not write to it from any new program.
- **How fresh is the data:** live.
- **Does the IT guide match what you saw?** Mostly — fields, XML and date format match — except the call limit (documented 60/min, real ~10/min).
- **Exit plan:** cache every answer so we need fewer calls; on a refusal (HTTP 429), wait and retry instead of failing. If Underwriting later offers a newer API or a nightly policy extract, move to it. (Tomorrow's class.)

## Finance file (from FinPay)

- **What it holds:** the premiums received this year, one row per payment: `policy_no`, `period`, `amount`, `paid_on` (DD/MM/YYYY), `receipt_no`.
- **Trusted source for:** money received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3, file drop: every night at 2 am FinPay writes `premiums_paid_YYYY-MM-DD.csv` into the `finance-drop` folder. FinPay has no API for other teams.
- **How fresh is the data:** one day behind. The file is complete for the day before; payments made today appear tomorrow.
- **Does the IT guide match what you saw?** Almost. Columns and schedule match, but the guide says `amount` is in rupees; the file actually stores paise (Mismatch 1) — 1845000 for a Rs 18,450 premium.
- **Exit plan:** keep our CSV reading in one place so a format change is a one-file fix. Treat "no row for this policy" as "unknown yet", not "not paid" — today's payment is not in the file until tomorrow. Later, ask Finance for an API or a longer history.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | It is the claims system and handlers update status there by hand; the guide names it trusted for claims and their status, and our pulls showed live statuses. |
| Customer's phone | CustomerHub | The guide names it trusted for customer contact details, and the pulls returned name, city and phone. |
| Policy start date | PolicyMaster | System of record for policies. CustomerHub's copy proved wrong on C-1208 (2021 vs 2026), and the finance payment date backs PolicyMaster. |
| Premium paid | Finance file | The guide names it trusted for money received, and rows carry FinPay receipt numbers. Amounts are in paise, so divide by 100. |
