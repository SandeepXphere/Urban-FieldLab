# Urban FieldLab

Offline-first field recorder for the **Urban Human–Technology Interaction Study**.

## Deploy the website
1. Open **Settings → Pages** in this repository.
2. Set the source to **GitHub Actions**.
3. The Pages workflow publishes the PWA at: https://sandeepxphere.github.io/Urban-FieldLab/
4. On Android Chrome, open the published site and use **Install app** / **Add to Home screen**.

## Build the Android APK
1. Open **Actions → Build Android APK**.
2. Choose **Run workflow** on `main`.
3. Download the `Urban-FieldLab-debug-APK` artifact from the successful run.

## Current v2 implementation
- IndexedDB local database for observations, sessions and audit entries (shared code path in PWA and Capacitor Android WebView).
- Full 49-column observation register structure from workbook v1.1: 32 capture fields and 17 derived/QC fields.
- T0/T1/T2 rounds, mode and observation-context dropdowns, session inheritance and permission/safety gate.
- Derived domain flags, pairwise/triple/all-four combinations, domain count and record QC.
- Session completion, review, edit/delete with reason, audit log and undo-last-created-record.
- Descriptive dashboard, observation/session/audit CSV export and JSON export.
- Password-encrypted AES-GCM backup and merge restore using PBKDF2-SHA256.
- Offline app shell with network-first HTML updates and old-cache cleanup.

## Storage and durability
The app stores records locally in the browser/WebView IndexedDB database. It does **not** upload records to a cloud service. The app requests persistent browser storage where supported, but the browser/OS can deny the request. Clearing site data, uninstalling the app, device loss or storage failure can still destroy local records. Create encrypted backups frequently and store them in institution-approved secure storage. A backup password cannot be recovered.

Cloud sync is intentionally not enabled by default because the study protocol specifies no personal cloud upload by default. Multi-device sync requires an institution-approved backend, authentication, access controls, encryption, retention policy and a reviewed data-management plan.

## Research safeguards and limitations
This software is an instrument prototype, not ethics approval, site permission or a validated research tool. Obtain the appropriate institutional ethics determination and transport-operator/venue permissions. Have a faculty mentor review the codebook and sampling workflow; run a pilot; test offline recovery, backup restore and workbook export equivalence before formal collection.

No names, photos, audio/video, GPS, contact list, Bluetooth scanning, face recognition, screen content, conversations or individual tracking are collected. T0/T1/T2 are repeated cross-sectional rounds, not longitudinal tracking of individuals. Observations are events, not guaranteed unique people. Associations do not establish causation or physiological effects.

## Versions
- App: 2.0 prototype
- Protocol: v1.0
- Companion workbook: v1.1
