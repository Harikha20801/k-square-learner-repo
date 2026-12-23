# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

Dear Farhan,

Thank you for the guide and for walking us through the four systems this morning — it let us build and test our claim page the same day.

While testing, we found three places where the guide no longer matches the systems. None of this is your fault: guides get old. Each check below takes about a minute:

1. **Finance amounts.** The guide says the CSV `amount` column is in rupees, but the file shows 1845000 for MM-POL-23310, whose receipt FP-88103 is Rs 18,450. Could you confirm the file stores paise?
2. **Policy start dates.** The guide says CustomerHub and PolicyMaster always show the same start date, but for MM-POL-28807 CustomerHub says 2021-10-01 and PolicyMaster says 01/10/2026. Is PolicyMaster the one we should trust?
3. **PolicyMaster call limit.** The guide says 60 calls a minute; our 15 read-only test calls were refused after 10. Should we plan around 10 a minute?

If it helps, we can send you the small test scripts — they only read. All we ask for now is read-only API access for two weeks, until 6 January 2027.

Thanks again — the guide made today much faster.
