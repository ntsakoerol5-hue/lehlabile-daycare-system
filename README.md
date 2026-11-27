# Lehlabile Daycare Report Management System

A mobile-friendly, static first-version learner register and four-term report-card tool for Lehlabile Daycare Centre.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Publish with GitHub Pages
1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then Save.
4. Wait for GitHub Pages to publish the site. The public URL will appear on that settings page.

## Features
- Learner register: add, edit, search and delete learner profiles.
- Four-term marks for configurable learning areas.
- Percentage validation and configurable achievement levels.
- Term averages, overall average, absence totals and configurable promotion threshold.
- Printable report card; use the browser print dialog and select “Save as PDF”.
- Editable centre details, academic year, subjects and grading descriptions.
- JSON backup export and restore.

## Important limitations of this first version
- Records are stored in the browser's local storage on the device where they are entered. They do **not** automatically sync between phones or computers.
- This is not a secure multi-user system. There is no server-side login, permissions, encrypted database or cloud backup.
- Do not use a shared/public device for real learner information. Export backups and store them securely.
- The default grading bands and promotion threshold are placeholders. Configure them to match the centre's approved assessment policy before issuing official reports.
- This tool is not an official Department of Education system or certification.

## Privacy
Use fictional data for demonstrations. Before storing real children's information, arrange appropriate access controls, secure hosting, backups and compliance with applicable South African privacy requirements (including POPIA).
