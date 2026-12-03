# FornaxTech US Careers

A mobile-friendly careers portal for candidates exploring US-based
technology opportunities with FornaxTech.

**Live website:**
https://itrecruitersachin.github.io/FornaxTech-US-Careers/\
**Recruitment contact:** sachin.r@fornaxtech.com

## Overview

The portal presents current job requirements, allows candidates to
search and filter opportunities, read full job descriptions, and prepare
an application email using their default email application.

The website is a static site hosted with GitHub Pages. Job listings and
their full descriptions are maintained in `index.html`.

## Current job listings

The current version contains these five requirements:

1.  **ML Palantir Foundry / FDE Engineer** --- Remote, USA; full-time,
    permanent W2; must align with Eastern Time business hours.
2.  **Salesforce Data 360 Architect** --- Remote, USA; full-time; up to
    25% travel. Candidates within approximately 90 minutes of Chicago,
    Detroit, New York or Los Angeles must be available onsite 2--3 days
    per week; candidates outside those areas may be considered fully
    remote.
3.  **Enterprise Architect -- Adobe Experience Cloud & Integrated
    Services** --- Remote, USA; full-time; occasional travel; no visa
    sponsorship. Principal Architect / Senior Director-level individual
    contributor.
4.  **AI Solutions Engineer** --- Onsite, Silver Spring, Maryland, USA;
    full-time; 3--5 years preferred; must already be authorized to work
    in the United States; no sponsorship.
5.  **Senior Engineer -- Data & Analytics** --- Onsite, Milwaukee,
    Wisconsin or Chicago, Illinois; full-time; 5+ years; Palantir
    Foundry experience is mandatory.

Job availability and details should be reconfirmed before candidates are
referred or applications are submitted.

## Candidate experience

-   Browse the five listed opportunities.
-   Search by keywords and filter by work arrangement or job category.
-   Open **View Full JD** to read the complete job description.
-   Select **Apply** / **Express Interest** to prepare an email
    application.
-   Send the email to `sachin.r@fornaxtech.com`.
-   Attach a current resume before sending.

### Application handling

The current application flow uses a `mailto:` link and opens the
candidate's default email application. The portal does **not** upload,
transmit, or store resumes or candidate application data. Candidates
must attach their resume manually and send the email themselves.

## Repository structure

``` text
FornaxTech-US-Careers/
├── index.html
└── README.md
```

-   `index.html` --- careers portal, styling, job data, full job
    descriptions, search/filter behavior and email application flow.
-   `README.md` --- project documentation.

## Updating job listings

Job content is maintained in `index.html`; there is no separate database
or recruiter admin dashboard in this version.

To update a job:

1.  Open the repository on GitHub.
2.  Open `index.html` and select the edit (pencil) option, or replace
    the file with an updated version.
3.  Find the job card data and the corresponding `jobDetails` entry in
    the JavaScript.
4.  Update the matching title, location, employment details, summary,
    search keywords and full JD content. Keep the card and full JD entry
    aligned.
5.  Commit the changes to the `main` branch.
6.  Wait for GitHub Pages to deploy, then refresh the live site.

To add or remove a job, update both the job card markup and the
corresponding `jobDetails` array so the **View Full JD** action
continues to open the correct description.

## Publishing with GitHub Pages

This repository is configured to publish from:

-   **Source:** Deploy from a branch
-   **Branch:** `main`
-   **Folder:** `/ (root)`

After committing changes to `main`, GitHub Pages publishes the updated
site at:

https://itrecruitersachin.github.io/FornaxTech-US-Careers/

No custom domain is required for this GitHub Pages URL. Leave the
**Custom domain** field blank unless a separately registered domain is
intentionally configured.

## Branding

The portal uses FornaxTech branding and its supplied logo/color
direction. The logo is embedded in the website HTML, so a separate logo
asset is not required for the current version.

## Important notes

-   Listings reflect the job requirements provided for this portal;
    confirm that each vacancy remains open before advertising or
    accepting candidate submissions.
-   Do not add confidential client information or sensitive candidate
    information to public job descriptions.
-   Confirm compensation, client identity, interview process and any
    other unprovided details with the hiring team before publishing
    them.
-   The site is a static candidate-facing portal, not an applicant
    tracking system (ATS). It does not provide recruiter login,
    application storage, resume upload, candidate status tracking or a
    database-backed job editor.

## Maintainer

**FornaxTech US Careers**\
Recruitment email: **sachin.r@fornaxtech.com**
