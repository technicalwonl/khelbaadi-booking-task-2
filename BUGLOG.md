# Task 2: Booking Engine Bug Fixes

## Bug log

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | On Friday and Saturday at Vijay Nagar (`VN-C1`, `VN-C2`), the 11 pm (`23:00–24:00`) slot was missing from the booking page (only 17 slots ending at `10 pm - 11 pm` appeared instead of 18). | `src/slots.js`, `openHours(pitch, date)`: always read `venue.closes` (`23:00`) and ignored `venue.lateClose` (`{ days: ["Fri", "Sat"], closes: "24:00" }` in `data/venues.json`). | Checked `venue.lateClose?.days.includes(day)` in `openHours` and used `venue.lateClose.closes` when applicable. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | A 5 pm (`17:00`) box cricket slot on a weekday was priced at Rs 800 (80,000 paise, off-peak) instead of Rs 1,400 (140,000 paise, peak). | `src/pricing.js`, `priceFor(pitch, date, hour)`: used strict inequality `if (hour > 17) price = table.peak;`, so `hour === 17` stayed at `table.offPeak` even though peak starts at `17:00` per `docs/booking-rules.md` section 2. | Changed `if (hour > 17)` to `if (hour >= 17)` in `priceFor`. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | Typing an Indian mobile number with `+91` (e.g., `+91 98260 12345`) failed validation with `"Please give a valid 10-digit Indian mobile number."` and only worked if `+91` was removed. | `src/phone.js`, `normalisePhone(raw)`: only stripped spaces (`raw.replace(/ /g, '')`) and immediately tested `/^[6-9]\d{9}$/`, failing to strip hyphens or a leading `+91`, `91` (when 12 digits remain), or `0` (when 11 digits remain) per `docs/booking-rules.md` section 4. | Updated `normalisePhone` to strip spaces and hyphens (`/[\s-]/g`), strip leading `+91`, or leading `91` with 10 digits after, or leading `0` with 10 digits after, before checking `/^[6-9]\d{9}$/`. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## Test results (before and after)

- **Before fixes:** 39 tests total — 22 passed, **17 failed**
- **After fixes:** 39 tests total — 25 passed, **14 failed** (3 fewer failing tests, 0 new failures)

## Screenshots (before and after)

- **C2 (Missing 11 pm slot on Saturday at Vijay Nagar):**
  - Before: `docs/screenshots/before-c2-saturday-11pm.png`
  - After: `docs/screenshots/after-c2-saturday-11pm.png`
- **C3 (Wrong 5 pm price on Thursday):**
  - Before: `docs/screenshots/before-c3-thursday-5pm.png`
  - After: `docs/screenshots/after-c3-thursday-5pm.png`
- **C5 (Phone number with `+91`):**
  - Before: `docs/screenshots/before-c5-phone-plus91.png`
  - After: `docs/screenshots/after-c5-phone-plus91.png`

## One thing I learned

Comparing the code directly against the written specification (`docs/booking-rules.md`) and reproducing each complaint on the live booking page first made it easy to pinpoint each single-line or small-function root cause (`lateClose` not checked, `>` instead of `>=`, and incomplete input normalisation) without introducing regressions.
