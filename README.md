# Urban FieldLab

**Urban Human–Technology Interaction Study**  
Offline-first, privacy-conscious fieldwork application for approved observational research.

## Live application
- Website / installable PWA: https://sandeepxphere.github.io/Urban-FieldLab/
- Repository: https://github.com/SandeepXphere/Urban-FieldLab

## Main modules
- **Home dashboard:** local counts, active session, storage and privacy reminders.
- **Session setup:** study round, transport/public setting, site, zone, sampling method, interval, observer code, permission and safety gates.
- **Site register:** site codes, mode/zone, permission authority/reference, validity dates and status. Sessions are blocked unless the site is currently approved, dates are valid, and mode/zone match.
- **Observation capture:** all 32 input fields from the workbook v1.1 plus 17 derived/QC columns (49 total).
- **Session register:** full session-log schema, duration, eligible/selected/saved counts, unclear events and protocol deviations.
- **Records and audit:** search, round filter, edit with required reason, deletion with required reason, audit events and undo-last-created-record.
- **Dashboard:** descriptive domain prevalence, denominators, unclear/missing values and mode summaries.
- **Study tools:** sample-size planning estimate and locally saved fieldwork readiness checklist.
- **Export and backup:** observation/session/audit CSV, JSON export, AES-GCM encrypted backup and merge restore.
- **Codebook and safeguards:** observational rules and study privacy limitations.
- **Offline PWA:** service-worker shell cache, IndexedDB storage and installable app metadata.

## Install
### Android website app (PWA)
1. Open the live website in Chrome on Android.
2. Use the browser menu → **Install app** or **Add to Home screen**.
3. Reopen the installed app while online once so the latest application shell is cached.

### Android APK
1. Open [GitHub Actions](https://github.com/SandeepXphere/Urban-FieldLab/actions).
2. Select **Build Android APK**.
3. Open the latest successful run and download **Urban-FieldLab-debug-APK** from Artifacts.
4. Install the debug APK on your Android device. Android may ask you to allow installation from that source.

The APK is a debug build for testing, not a signed Play Store release.

## Data storage and durability
The current implementation uses IndexedDB local storage in the PWA and Capacitor WebView. It persists across ordinary app restarts but is **not permanent storage**. Clearing browser/app data, uninstalling the app, device loss, or storage failure can destroy local records. The app requests persistent browser storage where supported, but the browser may deny it. Export and verify encrypted backups regularly.

### Supabase foundation (configured; record sync locked)
A Supabase project named **Urban-FieldLab** is provisioned in the Mumbai region. The database contains five tables: `ufl_observations`, `ufl_sessions`, `ufl_sites`, `ufl_settings`, and `ufl_audit`. Row-level security is enabled on every table; policies restrict access to rows whose `user_id` matches the authenticated account. The app includes Supabase account sign-in/sign-up and connection-check controls and uses only the public publishable key.

**Important:** automatic upload and multi-device record synchronisation are not enabled. The research protocol specifies no personal cloud upload by default. Keep real study records local until the faculty/institution confirms the ethics determination, venue/operator permissions, approved backend, data-management plan, access/retention rules and security review. After approval, implement and test a deliberate sync queue, conflict handling, deletion propagation and restore workflow before enabling uploads. Do not put research data in a personal cloud project without institutional authorisation.

## Study safeguards
This is a software instrument prototype, not ethics approval, site permission, or proof that the instrument is validated. Obtain the appropriate institutional ethics determination and written venue/operator permission. Have a faculty supervisor review the sampling plan and codebook, and complete a pilot plus backup/restore testing before formal data collection.

Do not collect names, faces, photographs, audio/video, GPS, phone-screen content, conversations, contact lists, Bluetooth scans, advertising identifiers, or individual tracking data. T0/T1/T2 are repeated cross-sectional rounds, not longitudinal tracking. Each row is one selected observation occasion; records do not guarantee unique people. Do not infer health, physiology, motives, income, identity or other personal traits. Associations do not establish causation.

## Technical notes
- Database schema v2 includes observations, sessions, audit, metadata, site register and checklist settings.
- Existing v2 local data are retained when the IndexedDB database upgrades.
- CSV files are spreadsheet-compatible; encrypted backup uses AES-GCM with PBKDF2-SHA256 key derivation.
- Backup passwords cannot be recovered.
- The Android workflow builds a debug APK through GitHub Actions.
