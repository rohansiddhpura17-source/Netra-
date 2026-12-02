# NETRA — My Personal Contributions (Git-Verified)

Never exaggerate or claim teammates' work as your own—external examiners often run `git log` or ask follow-up questions on code they suspect someone else wrote. Below is your **100% honest, Git-commit-verified breakdown** from `Meet-Kotecha/Netra` (`93` total commits).

---

## 1. Team vs Individual Commit Count

- **Total Repository Commits (`main` @ `50ab568`):** `93`
- **Meet Kotecha:** `47 commits` (`Meet-Kotecha` [45], `Meet` [2])
- **Digvijay Vaghela:** `26 commits` (`Digvijay-Vaghela` [19], `digvijayvaghela955` [7])
- **Rohan Siddhpura (You):** `20 commits` (`Rohan-Siddhpura` [15], `ROHAN SIDDHPURA` [2], `rohansiddhpura17-source` [3])

---

## 2. Exact Modules & Commits Built by You (Rohan)

### Phase 1 — Initial Relational Schema & Persons Directory (Oct 15, 2026)
- **`2bdd78c` & `4720e61`:** Created the initial `PersonsDirectory.aspx` UI and normalized relational SQL database script (`Schema.sql`).

### Phase 2 — Admin, Audit, Support & Complete 5-Page Settings Suite UI (Oct 16, 2026)
- **`09bedf5`:** Synchronized platform suite pages (`Alerts.aspx`, `BulkDataImport.aspx`, `Analytics.aspx`, `RiskAnalysis.aspx`), added designer controls, and added team avatar images (`Images/Digvijay.jpeg`, `Images/Meet.jpeg`, `Images/Rohan.jpeg`).
- **`37f8bbb`:** Fixed active sidebar route matching in `Site.Master.cs` for `Reports` and `BulkDataImport`.
- **`c86a720`:** Built `UserManagement.aspx` personnel directory UI (search filters, role badges, creation modal).
- **`99ea519`:** Built `AuditLogs.aspx` security event table and filter controls.
- **`59cad6b`, `2a08f29`, `382625e`:** Built `Settings.aspx` (profile & preferences) and `SecuritySettings.aspx` (2FA toggle, session log, header shield icon route).
- **`68b6c85`, `d82af32`, `b64ef79`, `0df8bfd`:** Built `NotificationSettings.aspx` (alert delivery channels & frequency) and header bell routing.
- **`b1a2a5d`, `1c217f9`, `2b0ea84`:** Built `AppearanceSettings.aspx` (dark/light theme options, accent swatches, density controls) and linked all Settings sub-tabs.
- **`34e6eda`:** Added `Support.aspx` and finalized navigation routing.

### Phase 3 — Live SQL Server (`NetraDB`) Backend Integration (Dec 2, 2026)
- **`f9dd4bd` — `Integrate PersonsDirectory, PersonProfile, and NetworkAnalysis graph with NetraDB`:**
  - Wired `PersonsDirectory.aspx.cs` search, risk filter, and `btnSavePerson_Click` to `PersonRepository`.
  - Wired `PersonProfile.aspx.cs` (`hfPersonId`, `LoadProfile`, `btnLinkCase_Click`, `btnAddAssociate_Click`) to link persons to cases (`CasePersons`) and associates (`PersonRelationships`).
  - Wired `NetworkAnalysis.aspx.cs` (`BuildGraph` using `HashSet<int>` + `JsonConvert`, `btnAddEdge_Click`) to feed live nodes and edges into the interactive SVG graph.
- **`3de122c` — `Bind dashboard KPIs, Analytics charts, and RiskAnalysis metrics to live database data`:**
  - Wired `Default.aspx.cs` (`GetDashboardKpis`, `GetMonthlyCaseSeries`, `GetCasesByCategory`, `GetCasesByDistrict`) to populate KPI cards and 3 Chart.js visualizations.
  - Wired `Analytics.aspx.cs` (`LoadAnalytics` LINQ grouping across date range, district, category, and severity) + dynamic insights.
  - Wired `RiskAnalysis.aspx.cs` (`ComputeDistrictRisks` weighted scoring + `btnExportRiskCsv_Click` CSV download).
- **`c1354bf` — `Persist user profile, security sessions, notification, and system preferences in SQL Server`:**
  - Wired `Settings.aspx.cs` (`UpdateUserProfile`, session refresh, logout revocation), `SecuritySettings.aspx.cs` (PBKDF2 password change, 2FA settings, active session revocation), `NotificationSettings.aspx.cs`, `AppearanceSettings.aspx.cs`, and `SystemPreferences.aspx.cs` to `UserRepository` & `SettingsRepository` with `AuditService` logging.

---

## 3. What Your Teammates Built (Know How It Works, Credit Them Honestly!)

- **Digvijay Vaghela:**
  - Engineered the 14-model / 6-repository Dapper DAL (`0efa287`) and `DbConnectionFactory`.
  - Built `Security/` (`BaseAuthenticatedPage`, `PasswordHasher` PBKDF2-SHA256, `AuditService`) (`59133d1`).
  - Wired `RegisterCase`, `CrimeCases`, `CrimeMap` (`3181a75`), `UserManagement` RBAC + `AuditLogs` DB pagination (`4dcb243`), and `ForgotPassword` token controls (`e6b0fd5`).
- **Meet Kotecha:**
  - Created `Site.Master` shell, Login/Dashboard/Analytics/Network UI, and `NetraDB_Schema.sql` (`2219525`).
  - Built `AIAssistantHandler.ashx` + `GlobalSearchHandler.ashx` (`ffe1eb8`).
  - Wired `InvestigationWorkspace`, EXIF `ImageInvestigation`, transactional `BulkDataImport` (`066cec8`), live `Alerts`/`Reports`/`Support` (`c4a7722`), and UTF-8/BOM encoding fixes (`9dbd8b6`, `50ab568`).

---

## 4. How to Answer "What Was Your Contribution?" in Your Viva (Ready Script)

> *"Sir/Ma'am, NETRA was a 3-member team effort—Meet Kotecha led the master layout, schema initialization, AI/Search handlers, and workspace/import modules; Digvijay Vaghela built our Dapper DAL repositories, PBKDF2/session security layer, and case/map/admin wiring; and my 20 commits focused on three main areas:*
> 1. *I designed the initial normalized relational schema and Persons Directory UI, then wired **`PersonsDirectory`, `PersonProfile`, and `NetworkAnalysis`** to `NetraDB` so investigators can manage suspects and explore their SVG link graph.*
> 2. *I connected our **Intelligence Dashboard (`Default.aspx`), `Analytics`, and `RiskAnalysis`** modules to live SQL aggregations, LINQ grouping, Chart.js charts, weighted district risk scoring, and CSV export.*
> 3. *I designed and connected the entire **5-page Settings & Security Preferences suite** (`Settings`, `SecuritySettings`, `NotificationSettings`, `AppearanceSettings`, `SystemPreferences`), persisting profile updates, PBKDF2 password changes, session revocation, notification toggles, and UI themes in SQL Server."*
