# Clinic Visit Tracker

**Team 404: Paper Not Found** · Florida International University · Capstone 1 · Fall 2026

A browser-based prototype that helps a community health clinic record visits digitally and see monthly screening and referral totals grouped by ZIP code.

> [!IMPORTANT]
> **Academic prototype — fictional data only.**
> This project was built for a university Capstone course. It is **not** a production-ready healthcare system. It must not be used to store real patient information, and it does not meet the security, privacy or record-keeping requirements of a real clinic.

![Monthly report by ZIP code for November 2026](docs/screenshots/report-november.png)

---

## Table of contents

- [Project overview](#project-overview)
- [Problem statement](#problem-statement)
- [Project objectives](#project-objectives)
- [Features](#features)
- [Technologies used](#technologies-used)
- [Installation and usage](#installation-and-usage)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Current limitations](#current-limitations)
- [Future improvements](#future-improvements)
- [AI assistance disclosure](#ai-assistance-disclosure)
- [Team members](#team-members)

---

## Project overview

Clinic Visit Tracker is a small, self-contained web page. A user enters a visit with four pieces of information: the visit date, a five-digit ZIP code, whether a screening was completed, and whether a referral was made. The page then calculates monthly totals for each ZIP code.

The whole application is a single `index.html` file. It runs entirely in the browser and needs no installation, login, server or internet connection. It is preloaded with four fictional visit records so the same demonstration can be repeated.

The on-screen title of the prototype is "Clinic Visit & ZIP Report Demo".

## Problem statement

The clinic in our case study, a community clinic in Homestead, Florida, records visits on paper. Each month, staff prepare screening and referral totals by ZIP code by counting the paper records by hand. This takes time and is easy to get wrong.

The people involved are:

- **Clinic staff**, who record visits
- **A reporting coordinator**, who prepares the monthly totals
- **Supervised volunteers**, who help with entry and change often

## Project objectives

The objectives of this prototype are to:

1. Show how a visit can be recorded digitally using only the four fields needed for the monthly report.
2. Calculate monthly totals by ZIP code automatically from the recorded visits, instead of counting by hand.
3. Prevent a common entry error by accepting only valid five-digit ZIP codes.
4. Keep the demonstration repeatable, with a one-click reset to the same starting data.
5. Avoid collecting personal information. No names, addresses, dates of birth or other patient details are requested.

## Features

| Feature | What it does |
|---------|--------------|
| **Visit entry form** | Enter a visit date, a ZIP code, and Yes/No for *Screening completed* and *Referral made*. A confirmation message is shown after each visit is added. |
| **ZIP code validation** | Only exactly five digits are accepted. Letters cannot be typed, input stops at five digits, and an incomplete ZIP shows an error and is not saved. A missing date is also rejected. |
| **Monthly report by ZIP code** | Choose a month to see one row per ZIP code with total visits, screenings and referrals, plus an **All ZIPs** total row. Totals are calculated from the records, not typed in. |
| **Immediate updates** | The report updates as soon as a visit is added. It switches to the month of the new visit and briefly highlights the changed row. |
| **Visit log** | An **All visit records** table lists every visit in date order. |
| **Reset demo data** | Restores the four original fictional records and returns the report to November 2026. |
| **Fictional-data banner** | A banner at the top of the page reads "Showcase prototype — fictional data only". |
| **Works offline** | No external files, fonts, scripts or network requests. |

### Starting data (fictional)

| Visit date | ZIP code | Screening | Referral |
|------------|----------|-----------|----------|
| Nov 5, 2026 | 33030 | Yes | No |
| Nov 6, 2026 | 33030 | Yes | Yes |
| Nov 7, 2026 | 33033 | No | No |
| Dec 1, 2026 | 33030 | Yes | Yes |

### Screenshots

| After adding a November visit for 33033 | ZIP code validation |
|---|---|
| ![ZIP 33033 shows 2 visits, 1 screening and 1 referral after a visit is added](docs/screenshots/visit-added.png) | ![Error message for a four-digit ZIP code](docs/screenshots/zip-validation.png) |

## Technologies used

- **HTML5** for page structure and the form
- **CSS3** for layout and styling (embedded in `index.html`)
- **JavaScript** with no libraries, for validation, record handling and report calculations (embedded in `index.html`)

There are no frameworks, build tools, package managers, backend services or databases. All data is held in memory in the browser tab.

## Installation and usage

### Option 1: Open the file directly

1. Download or clone this repository:
   ```bash
   git clone https://github.com/Dtels242/clinic-visit-tracker.git
   ```
2. Open `index.html` in a modern web browser (double-click it, or drag it into a browser window).

Nothing needs to be installed.

### Option 2: GitHub Pages

The project is ready for GitHub Pages with no build step.

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the **main** branch and the **/ (root)** folder, then click **Save**.
5. After a minute or two the app is available at:
   `https://dtels242.github.io/clinic-visit-tracker/`

The repository includes an empty `.nojekyll` file so GitHub Pages serves the files as they are.

### Using the app

1. **Add a visit:** choose a visit date, type a five-digit ZIP code, choose Yes or No for screening and referral, then click **Add visit**.
2. **View a report:** pick a month from the **Month** list to see totals by ZIP code.
3. **Start over:** click **Reset demo data** to restore the original fictional records.

### Quick demonstration (under one minute)

1. Note the November 2026 starting totals: ZIP 33030 = 2 visits, 2 screenings, 1 referral; ZIP 33033 = 1 visit, 0 screenings, 0 referrals.
2. Type `3303` as the ZIP code and click **Add visit**. The entry is blocked.
3. Change the ZIP to `33033`, set Screening and Referral to **Yes**, and click **Add visit**. ZIP 33033 changes to 2 visits, 1 screening, 1 referral.
4. Switch the month to **December 2026**. Only the December 1 visit is counted.
5. Click **Reset demo data**.

## Project structure

```
clinic-visit-tracker/
├── index.html              # The complete application (HTML, CSS and JavaScript)
├── README.md               # Project documentation (this file)
├── .gitignore              # Files Git should not track
├── .nojekyll               # Tells GitHub Pages to serve files without Jekyll processing
└── docs/
    ├── TESTING.md          # Manual test checklist and recorded test results
    └── screenshots/        # Images used in this README
        ├── report-november.png
        ├── report-december.png
        ├── visit-added.png
        └── zip-validation.png
```

## Testing

A step-by-step manual checklist and the recorded automated results are in [`docs/TESTING.md`](docs/TESTING.md). It covers:

- **Visit entry form:** a valid visit is added and a missing date is rejected
- **ZIP code validation:** short, empty and non-numeric ZIP codes are rejected
- **Monthly reporting:** correct totals for November and December 2026, immediate updates and month filtering
- **Reset:** the original data is restored and the demo can be repeated

**Summary:** on December 14, 2026, 30 automated checks were run in Chromium, both with the file opened directly and with it served over HTTP the way GitHub Pages serves it. All 30 passed in both modes, with no JavaScript errors. Other browsers and the live GitHub Pages site have not yet been tested. See `docs/TESTING.md` for details.

## Current limitations

This is a demonstration only. It does **not** include:

- Real patient data (all records are fictional)
- User login, accounts or role-based permissions
- A backend server or database
- Persistent storage: **visits added during a session disappear when the page is reloaded**
- Backups or data recovery
- Data export
- Editing or deleting individual visits
- Full patient intake, medical records or appointment scheduling
- Integration with any vaccine registry or other external system
- A production deployment, or any security or privacy compliance review

## Future improvements

Possible next steps if the project continues:

- Test the workflow with representative users: clinic staff, a reporting coordinator and volunteers
- Decide how visit records would be stored securely and kept between sessions
- Add sign-in and role-based access so each user sees only what they need
- Plan backups and recovery
- Review whether a cloud-based clinic service or a custom web application is the better long-term approach, including a check of any specific vendor's security, support and data-export terms
- Add a way to export monthly reports for the reporting coordinator

These are proposals only. None of them is implemented in this repository.

## AI assistance disclosure

An AI assistant, **Claude** by Anthropic, was used during this project to:

- Generate the HTML, CSS and JavaScript code for the prototype in `index.html`
- Run automated browser checks on the prototype and record the results in `docs/TESTING.md`
- Draft this README, the testing document and the repository setup

The project idea, case study, scope and requirements came from the team. Team members are responsible for reviewing all AI-generated content and confirming that its use follows the course's academic integrity and AI-use policies.

## Team members

**Team 404: Paper Not Found**

- Ana Lia Miranda Diaz
- David Telusnord
- Sebastian Franklin Deoleo
- Angel Raul Ramos Rodriguez
- Pedro Javier Sotomayor

Florida International University · Capstone 1 · Fall 2026
