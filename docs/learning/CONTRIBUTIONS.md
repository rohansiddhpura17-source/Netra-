# NETRA — Team & Individual Contributions

This document reflects **exact, unmodified Git commit authorship** verified from the 93 commits in `Meet-Kotecha/Netra` (`main` @ `50ab568`). No authorship has been fabricated or altered.

---

## 1. Team Summary Across Repository History (93 Commits)

| Team Member | Git Author Identities in Repo | Total Commits | Primary Technical Focus |
| :--- | :--- | :---: | :--- |
| **Meet Kotecha** | `Meet-Kotecha` (45), `Meet` (2) | **47** | Master layout (`Site.Master`), Login & Password Reset UI, Intelligence Dashboard, Crime Analytics, Risk & Anomaly Analysis, Network Analysis SVG UI, AI Assistant UI + Live DB Handler (`AIAssistantHandler.ashx`), `NetraDB_Schema.sql` initialization, Investigation Workspace / Image Investigation / Bulk Import DB wiring, Alerts / Reports / Support live wiring, UTF-8/BOM encoding fixes |
| **Digvijay Vaghela** | `Digvijay-Vaghela` (19), `digvijayvaghela955` (7) | **26** | Register Case & Crime Cases pages, Leaflet GIS `CrimeMap`, Reports UI, Dapper Data Access Layer (`DbConnectionFactory`, 14 Models, 6 Repositories), Security Layer (`BaseAuthenticatedPage`, `PasswordHasher` PBKDF2-SHA256, `AuditService`), RBAC (`UserManagement`), `AuditLogs` DB integration, `ForgotPassword` token controls |
| **Rohan Siddhpura** | `Rohan-Siddhpura` (15), `ROHAN SIDDHPURA` (2), `rohansiddhpura17-source` (3) | **20** | Relational SQL schema initiation (`Schema.sql`), `PersonsDirectory`, `PersonProfile`, `NetworkAnalysis` DB integration, Dashboard/Analytics/RiskAnalysis DB binding, `UserManagement` & `AuditLogs` UI, complete Settings & Preferences suite (`Settings`, `SecuritySettings`, `NotificationSettings`, `AppearanceSettings`, `SystemPreferences`) + SQL persistence, `Support`, `Site.Master` routing fixes |

---

## 2. Rohan Siddhpura's Verified Individual Contributions (20 Commits)

### Phase A — Initial Relational Database Design & Persons Module (Oct 15, 2026)
- `2bdd78c` & `4720e61`: Created the initial `PersonsDirectory.aspx` UI and normalized SQL relational database schema script (`Schema.sql`).

### Phase B — Admin, Audit, Support & Complete Settings Suite UI (Oct 16, 2026)
- `09bedf5`: Platform suite synchronization: added/updated `Alerts.aspx`, `BulkDataImport.aspx`, `Analytics.aspx`, `RiskAnalysis.aspx`, `ForgotPassword` designer controls, and team images (`Images/Digvijay.jpeg`, `Images/Meet.jpeg`, `Images/Rohan.jpeg`).
- `37f8bbb`: Fixed active sidebar route matching in `Site.Master.cs` for Reports and Bulk Data Import.
- `c86a720`: Built `UserManagement.aspx` personnel directory UI with search filters, role badges, and creation modal.
- `99ea519`: Built `AuditLogs.aspx` security event tracking table and filter controls.
- `59cad6b`, `2a08f29`, `382625e`: Created `Settings.aspx` and `SecuritySettings.aspx` (2FA controls, active session list, header shield route).
- `68b6c85`, `d82af32`, `b64ef79`, `0df8bfd`: Created `NotificationSettings.aspx` (delivery channels & email frequency) and wired header bell routing.
- `b1a2a5d`, `1c217f9`, `2b0ea84`: Built `AppearanceSettings.aspx` with theme engine, accent swatches, and density options; linked all settings navigation tabs.
- `34e6eda`: Added `Support.aspx` and finalized navigation routing.

### Phase C — Live SQL Server (`NetraDB`) Integration Sprint (Dec 2, 2026)
- `f9dd4bd`: **Integrated `PersonsDirectory`, `PersonProfile`, and `NetworkAnalysis` with `NetraDB`**:
  - Wired `PersonRepository` queries, `Add Person` persistence, case-linking and associate-linking actions on `PersonProfile`, and server-built `GraphJson` (nodes & edges from `Persons`, `PersonRelationships`, and `CasePersons`) in `NetworkAnalysis.aspx.cs`.
- `3de122c`: **Bound Dashboard KPIs, `Analytics` charts, and `RiskAnalysis` metrics to live `NetraDB` data**:
  - Wired `Default.aspx.cs` (`GetDashboardKpis`, `GetMonthlyCaseSeries`, `GetCasesByCategory`, `GetCasesByDistrict`), `Analytics.aspx.cs` (multi-filter LINQ aggregations & Chart.js JSON), and `RiskAnalysis.aspx.cs` (dynamic district risk scoring & CSV export).
- `c1354bf`: **Persisted User Profile, Security Sessions, Notifications, Appearance & System Preferences in SQL Server**:
  - Wired `Settings.aspx.cs`, `SecuritySettings.aspx.cs` (PBKDF2 password change, 2FA toggle, session revocation), `NotificationSettings.aspx.cs`, `AppearanceSettings.aspx.cs`, and `SystemPreferences.aspx.cs` to `UserRepository` and `SettingsRepository` with full `AuditService` logging.

---

## 3. Collaborator Highlights (Team Effort)

- **Digvijay Vaghela** engineered the core 14-model / 6-repository Dapper DAL (`0efa287`), PBKDF2-SHA256 `PasswordHasher`, `BaseAuthenticatedPage`, `AuditService` (`59133d1`), Case Management/Map DB wiring (`3181a75`), and `UserManagement`/`AuditLogs` RBAC & pagination (`4dcb243`).
- **Meet Kotecha** created `NetraDB_Schema.sql` (`2219525`), led the core UI/UX dashboard and Leaflet/Chart.js frontend iterations, built `AIAssistantHandler.ashx` & `GlobalSearchHandler.ashx` (`ffe1eb8`), wired `InvestigationWorkspace`, `ImageInvestigation` EXIF forensics, and transactional `BulkDataImport` (`066cec8`), connected `Alerts`/`Reports`/`Support` (`c4a7722`), and resolved UTF-8/BOM encoding (`9dbd8b6`, `50ab568`).

---

## 4. Note on Independent Earlier Prototype (`rohansiddhpura17-source/NETRA`)

Separately from this team Web Forms repository (`Meet-Kotecha/Netra`), Rohan also built an independent ASP.NET Core 10 MVC / EF Core prototype (`rohansiddhpura17-source/NETRA`). Both repositories are preserved cleanly without mixing histories.
