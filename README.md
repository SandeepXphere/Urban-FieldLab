# Urban FieldLab

Offline-first progressive web app for the Urban Human–Technology Interaction Study (Delhi-NCR).

## Deploy
GitHub Pages is configured through **Settings → Pages → Deploy from a branch → main → / (root)**. The app is installable from a supported mobile browser after the site is served over HTTPS.

## Current scope
- Anonymous session and observation entry
- Local browser storage and offline shell caching
- T0/T1/T2 rounds and four visible domains
- Pairwise, triple and all-four derived presence fields
- Descriptive prevalence, CSV export and JSON backup/restore

## Important limitations
This release does **not** include cloud synchronisation or an Android APK. Browser local storage is not encrypted by default. It is a prototype and must be validated against the approved protocol and workbook v1.1 before research use. Obtain institutional ethics determination and venue/operator permission. No identifying observations, photos, audio, GPS, phone-screen content or conversations.

## Data logic
Presence flags are derived from codes. Unclear codes produce null values. Combination fields are null when any included domain is unclear, 1 when all included domains are present, otherwise 0.
