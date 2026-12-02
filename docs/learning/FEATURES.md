# NETRA — Implemented Features & User Workflows

Every feature documented here maps directly to its implemented `.aspx` page, `.ashx` handler, and repository methods in the final submission.

---

## 1. Feature Catalog by Functional Area

### A. Authentication, Recovery & Shell
1. **Sign In (`Login.aspx` / `.cs`):** Authenticates by Email or Full Name using `PasswordHasher.VerifyPassword`, upgrades legacy SHA-256 hashes on first login, creates a SQL-tracked session in `UserSessions`, computes avatar initials, and logs `USER_LOGIN` / `LOGIN_FAILED`.
2. **Token-Based Password Recovery (`ForgotPassword.aspx` / `.cs`):** Generates a 36-char cryptographic hex token (`18` random bytes, 30-minute UTC expiry), saves it to `Users.ResetToken`, emails via SMTP if `SmtpHost` is set (or pre-fills locally when unconfigured), and lets the user reset their password via `btnConfirmReset_Click`.
3. **Master Navigation & Live Search (`Site.Master` / `.cs` + `GlobalSearchHandler.ashx`):** Displays role-aware navigation highlighting, unread alert badge counter (`UnreadAlertCount`), and debounced (200 ms) live search dropdown across `CrimeCases` and `Persons`.

### B. Operational Intelligence & Case Workflows
4. **Intelligence Dashboard (`Default.aspx` / `.cs`):** Displays 6 live SQL KPIs (`TotalCases`, `OpenCases`, `ClosedCases`, `HighSeverityCases`, `ActiveAlerts`, `TotalPersons`), 6-month trend line chart, crime category doughnut chart, district bar chart, top districts, and recent alerts.
5. **Crime Cases Directory (`CrimeCases.aspx` / `.cs`):** Filterable directory (`Search`, `CrimeType`, `Severity`, `StatusID`, `District`) with an inline inspection drawer (`pnlCaseDetail`) allowing investigators to update `StatusID` and post `CaseNotes`.
6. **Register New Crime Case (`RegisterCase.aspx` / `.cs`):** Full intake form with `CAS-yyyy-MMddHHmmss` auto-numbering (and collision-safe UUID fallback), Modus Operandi appending, evidence file upload into `~/App_Data/Uploads`, automatic suspect/victim linking (or auto-creation in `Persons`), and automatic `Alerts` creation for `High` / `Critical` cases.
7. **Investigation Workspace (`InvestigationWorkspace.aspx` / `.cs`):** Unified case cockpit combining case selector dropdown, editable case summary, status updater, Leaflet mini-map (`ActiveLatJson`/`ActiveLngJson`), timestamped investigation notes, evidence file attachment, and linked persons list.

### C. Spatial, Network, Forensic & AI Analysis
8. **Crime Intelligence Map (`CrimeMap.aspx` / `.cs`):** Interactive **Leaflet 1.9.4** dark GIS map (`CartoDB dark_all` tiles) with dynamic client-side timeframe, district, and crime-type filtering, custom severity markers, popup deep links to `InvestigationWorkspace.aspx`, and fallback coordinate spreading near `[12.9716, 77.5946]`.
9. **Crime Analytics (`Analytics.aspx` / `.cs`):** Multi-filter analytical workspace computing Filtered Count, Average/Day, Top Crime Type share %, Top District, and 3 Chart.js visualizations (Daily Incident Trend, Category Distribution, Severity Breakdown) plus natural-language insight summaries.
10. **Risk & Anomaly Analysis (`RiskAnalysis.aspx` / `.cs`):** Computes district-level Risk Scores (`min(100, 25 + 25*Critical + 15*High + 5*Total)`), categorizes districts as `CRITICAL` / `ELEVATED` / `MODERATE`, shows anomaly alerts, and supports one-click **CSV Export** (`Netra_RiskAnalysis.csv`).
11. **Persons Directory (`PersonsDirectory.aspx` / `.cs`):** Searchable suspect/person registry with Risk Level filtering and an "Add Person" modal persisting directly to `dbo.Persons`.
12. **Person Profile (`PersonProfile.aspx` / `.cs`):** Detailed dossier displaying mugshot, demographics, risk badge, linked cases (`CasePersons`), known associates (`PersonRelationships`), and forms to link new cases or new person-to-person relationships.
13. **Network & Link Analysis (`NetworkAnalysis.aspx` / `.cs`):** Builds a combined graph (`GraphJson`) of `Persons` (cyan circles) and linked `CrimeCases` (red squares) connected by `PersonRelationships` and `CasePersons` edges, rendered dynamically inside an interactive SVG canvas with node inspector and an "Add Relationship Edge" form.
14. **Image Investigation (`ImageInvestigation.aspx` / `.cs`):** Forensic image uploader validating extensions (`.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`), storing uploads in `App_Data/Uploads`, computing full SHA-256 digest, decoding GDI+ EXIF camera make/model, capture timestamp, and binary GPS coordinates, rendering a base64 preview, and optionally recording forensic metadata into `CaseNotes`.
15. **NETRA AI Assistant (`AIAssistant.aspx` + `AIAssistantHandler.ashx`):** Chat interface sending JSON queries via `fetch()` to `AIAssistantHandler.ashx`, which builds a live `NetraDB` context snapshot and calls an OpenAI-compatible endpoint (or falls back gracefully to a deterministic SQL briefing).

### D. Alerts, Data Ingestion, Reporting, Admin & Settings
16. **Alerts Console (`Alerts.aspx` / `.cs`):** Filter alerts by Severity and Read/Unread status, mark individual or all alerts as read (`MarkAllAsRead`), and broadcast new operational alerts.
17. **Reports & CSV Export (`Reports.aspx` / `.cs`):** Live preview (`GridView`) and RFC-escaped CSV download (`Netra_<Type>_yyyyMMdd_HHmm.csv`) across 3 datasets (`CrimeCases`, `Persons`, `AuditLogs`) within customizable date ranges.
18. **Bulk Data Import (`BulkDataImport.aspx` / `.cs`):** Parses uploaded `.csv` files (handling quoted commas and optional headers) for `CrimeCases` or `Persons` inside an explicit SQL transaction (`BeginTransaction` / `Commit` / `Rollback`) and logs batch metrics into `BulkDataImports`.
19. **User Management (`UserManagement.aspx` / `.cs` — Admin Only):** Enforces `RequireRole("Administrator", "Admin")`, lists all staff with role badges, and supports creating users (hashing passwords with PBKDF2), editing roles/departments, and toggling `IsActive` (while blocking self-deactivation and revoking sessions on deactivation).
20. **Audit Logs (`AuditLogs.aspx` / `.cs`):** Server-paginated (`25` per page) security and activity trail filterable by keyword, time window (`24h`/`7d`/`30d`/`All`), module, and action, with CSV export (`AUDIT_EXPORT_CSV`).
21. **Settings Suite (`Settings.aspx`, `SecuritySettings.aspx`, `NotificationSettings.aspx`, `AppearanceSettings.aspx`, `SystemPreferences.aspx`):** Persists profile updates + logout/session termination (`Settings`), password changes + 2FA toggles + remote session revocation (`SecuritySettings`), alert channel preferences (`NotificationSettings`), UI accent/theme/density (`AppearanceSettings`), and analyst defaults/locale (`SystemPreferences`).
22. **Support (`Support.aspx` / `.cs`):** Authenticated help & documentation reference view.

---

## 2. Core User Workflow Diagram

```mermaid
flowchart TD
    Start["User Opens NETRA"] --> Login["Login.aspx (Email/Name + Password)"]
    Login -->|Invalid| AuditFail["AuditLogs: LOGIN_FAILED"]
    Login -->|Valid PBKDF2| Session["Create UserSessions Row + Session Cookies"]
    Session --> Dash["Default.aspx (Dashboard KPIs & Charts)"]

    Dash --> RegCase["RegisterCase.aspx: Create Case + Upload Evidence + Auto-Link Persons"]
    RegCase -->|High/Critical Severity| AlertAuto["Create Alert in dbo.Alerts"]
    RegCase --> Workspace["InvestigationWorkspace.aspx: Update Status, Notes & GIS Map"]

    Dash --> Map["CrimeMap.aspx: Leaflet Dark GIS Filtering"]
    Dash --> Analytics["Analytics.aspx & RiskAnalysis.aspx: Trends & CSV Export"]
    Dash --> Network["NetworkAnalysis.aspx: SVG Graph of Persons & Cases"]
    Dash --> Img["ImageInvestigation.aspx: SHA-256 + EXIF Camera & GPS"]
    Dash --> AI["AIAssistant.aspx -> AIAssistantHandler.ashx: Live NetraDB Query"]
    Dash --> Bulk["BulkDataImport.aspx: Transactional CSV Ingestion"]
    Dash -->|Admin Role Only| Admin["UserManagement.aspx & AuditLogs.aspx"]
```
