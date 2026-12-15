# Testing — Clinic Visit Tracker

This document explains how to test the prototype by hand and records the results of the automated checks that were run before upload.

All data used in testing is fictional.

## 1. Manual test checklist

Open `index.html` in a browser (or the GitHub Pages URL). Click **Reset demo data** before you start.

### Monthly reporting (starting state)

| # | Action | Expected result |
|---|--------|-----------------|
| 1 | Look at the report | Month shows **November 2026** |
| 2 | Read the ZIP 33030 row | 2 visits · 2 screenings · 1 referral |
| 3 | Read the ZIP 33033 row | 1 visit · 0 screenings · 0 referrals |
| 4 | Read the **All ZIPs** row | 3 · 2 · 1 |

### ZIP code validation

| # | Action | Expected result |
|---|--------|-----------------|
| 5 | Type `3303` in ZIP code and click **Add visit** | Red message "ZIP code must be exactly 5 digits." No visit is added |
| 6 | Leave ZIP code empty and click **Add visit** | Same message. No visit is added |
| 7 | Try to type letters in ZIP code | Letters do not appear |
| 8 | Try to type more than 5 digits | Field stops at 5 digits |

### Visit entry form

| # | Action | Expected result |
|---|--------|-----------------|
| 9 | Clear the visit date and click **Add visit** | Message "Please choose a visit date." No visit is added |
| 10 | Enter date **11/20/2026**, ZIP **33033**, Screening **Yes**, Referral **Yes**, then click **Add visit** | Green confirmation message; the visit appears in **All visit records** |
| 11 | Look at the form after adding | ZIP is cleared, both answers return to **No**, the date is kept |

### Monthly reporting (after adding)

| # | Action | Expected result |
|---|--------|-----------------|
| 12 | Read the ZIP 33033 row | Changes immediately to 2 visits · 1 screening · 1 referral |
| 13 | Read the ZIP 33030 row | Unchanged: 2 · 2 · 1 |
| 14 | Switch the month to **December 2026** | Only one row: ZIP 33030 · 1 · 1 · 1 |

### Reset

| # | Action | Expected result |
|---|--------|-----------------|
| 15 | Click **Reset demo data** | Report returns to November 2026 with the starting totals (steps 2–4); the visit log shows the 4 original records |
| 16 | Add a visit, then reload the page | The added visit is gone (known limitation: no storage) |

## 2. Automated check results

These checks were run with an automated browser script (Playwright) while preparing the repository. The script itself is not included in this repository, to keep the project free of extra dependencies.

- **Date:** December 14, 2026
- **Browser:** Chromium 158 (headless), desktop window 1280 × 800, plus one phone-width check at 390 px
- **File tested:** `index.html` in this repository
- **Two ways of opening the app:**
  - **File:** opened directly from disk (`file://`), as when a user double-clicks `index.html`
  - **HTTP:** served from a local web server at `/clinic-visit-tracker/`, the same kind of sub-path GitHub Pages uses
- **Result:** 30 of 30 checks passed in both modes. No JavaScript errors.

| Area | Check | File | HTTP |
|------|-------|------|------|
| Page | Banner reads 'Showcase prototype — fictional data only' | ✅ Pass | ✅ Pass |
| Page | Loads no external resources | ✅ Pass | ✅ Pass |
| Monthly report | Defaults to November 2026 | ✅ Pass | ✅ Pass |
| Monthly report | Nov 2026: 33030 = 2 visits / 2 screenings / 1 referral | ✅ Pass | ✅ Pass |
| Monthly report | Nov 2026: 33033 = 1 / 0 / 0 | ✅ Pass | ✅ Pass |
| Monthly report | All ZIPs total row = 3 / 2 / 1 | ✅ Pass | ✅ Pass |
| Monthly report | Visit log lists the 4 fictional records | ✅ Pass | ✅ Pass |
| ZIP validation | Rejects ZIP '1234' (no record added, error shown) | ✅ Pass | ✅ Pass |
| ZIP validation | Rejects ZIP '' (no record added, error shown) | ✅ Pass | ✅ Pass |
| ZIP validation | Rejects ZIP 'abcde' (no record added, error shown) | ✅ Pass | ✅ Pass |
| ZIP validation | Rejects ZIP '33 03' (no record added, error shown) | ✅ Pass | ✅ Pass |
| ZIP validation | Strips non-digits while typing ('33a0x3' -> '3303') | ✅ Pass | ✅ Pass |
| ZIP validation | Limits ZIP to 5 digits | ✅ Pass | ✅ Pass |
| Visit entry form | Rejects a missing visit date | ✅ Pass | ✅ Pass |
| Visit entry form | Valid visit is added (5 records) | ✅ Pass | ✅ Pass |
| Visit entry form | Stored values match input | ✅ Pass | ✅ Pass |
| Visit entry form | Confirmation message shown | ✅ Pass | ✅ Pass |
| Visit entry form | Form resets ZIP and yes/no fields, keeps the date | ✅ Pass | ✅ Pass |
| Monthly report | Updates immediately: 33033 = 2 / 1 / 1 | ✅ Pass | ✅ Pass |
| Monthly report | 33030 unchanged at 2 / 2 / 1 | ✅ Pass | ✅ Pass |
| Monthly report | Total row updates to 4 / 3 / 2 | ✅ Pass | ✅ Pass |
| Monthly report | December 2026 counts only the Dec 1 record (33030 = 1 / 1 / 1) | ✅ Pass | ✅ Pass |
| Monthly report | Visit in a new month switches report to that month and adds it to the month list | ✅ Pass | ✅ Pass |
| Reset | Restores the 4 original records | ✅ Pass | ✅ Pass |
| Reset | Returns report to November 2026 with original totals | ✅ Pass | ✅ Pass |
| Reset | Removes months that only came from added visits | ✅ Pass | ✅ Pass |
| Reset | A second demo round works after reset | ✅ Pass | ✅ Pass |
| Known limitation | Added visits are not kept after reload (no storage) | ✅ Pass | ✅ Pass |
| Page | No JavaScript errors | ✅ Pass | ✅ Pass |
| Page | Works at phone width (390 px) | ✅ Pass | ✅ Pass |

### What was not tested

- Browsers other than Chromium (for example Safari and Firefox). Please check the app in the browsers your team will use.
- The live GitHub Pages site itself, because the repository has not been published yet. Repeat the manual checklist once Pages is turned on.
- Screen readers and other assistive technology.
- Use by real clinic staff, coordinators or volunteers.
