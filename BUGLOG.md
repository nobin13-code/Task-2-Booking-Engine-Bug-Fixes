# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Vijay Nagar did not offer the 23:00-24:00 Saturday slot despite the board saying it stays open until midnight. | `src/slots.js`, `openHours()`: it always used `venue.closes` and ignored the configured Friday/Saturday `lateClose` rule. | Select `lateClose.closes` when the date's weekday is listed in `lateClose.days`. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | A Thursday 17:00 box-cricket booking was priced at Rs 800 instead of Rs 1,400. | `src/pricing.js`, `priceFor()`: `hour > 17` left the 17:00 start in off-peak pricing. | Change the peak boundary to `hour >= 17`. Also use `weekdayOf(date)` for the weekend surcharge so the date is interpreted in IST. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | A valid Indian mobile number entered with `+91` was rejected. | `src/phone.js`, `normalisePhone()`: it removed spaces only and validated the country-code prefix as part of the 10-digit number. | Remove spaces and hyphens, strip the permitted `+91`, `91`, or `0` prefix, then validate and return the 10 digits. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## The migration I added

File name, what it creates, and why a check in JavaScript alone could not stop double bookings.

## Replay results

- Self-check day 2026-11-28: paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.
- Proof day 2026-12-05: paste the `fingerprint` line.

## One thing I learned

Small boundary and input-normalisation mistakes can make a booking rule behave differently from the written specification. Tests that cover the exact boundary (17:00), configured late hours, and equivalent phone-number formats make these regressions visible.
