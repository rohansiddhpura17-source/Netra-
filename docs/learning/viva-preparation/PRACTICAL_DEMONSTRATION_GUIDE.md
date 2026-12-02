# NETRA — Practical Demonstration Guide (UI to SQL Trace)

> **Important Honesty Note for Examiner & Environment:**  
> Because this submission targets **ASP.NET Web Forms on .NET Framework 4.8.1** (`Netra.csproj`), compiling and running it live requires **Windows Visual Studio + IIS Express + SQL Server LocalDB (`NetraDB_Schema.sql`)** (macOS cannot execute `.NET 4.8.1` Web Forms natively). Every trace, control ID, C# method, and SQL query below is verified directly from the committed source code—do not claim a feature was runtime-tested on Mac; run it on Windows IIS Express for live demo!

---

## 1. Login
1. **Screen to open:** `/Login.aspx`
2. **Button / Control:** `txtUsername` (`Login.aspx` L214), `txtPassword` (L228), `btnSignIn` (`OnClick="btnSignIn_Click"`, L244)
3. **Frontend file:** `Login.aspx` (L208–245)
4. **C# Handler:** `Login.btnSignIn_Click` in `Login.aspx.cs` (L19–71)
5. **Repositories:** `UserRepository`, `AuditRepository` (via `AuditService.Log`)
6. **SQL Queries:** `GetByEmailOrName` (`SELECT TOP 1 u.*, r.RoleName FROM dbo.Users u INNER JOIN dbo.Roles r ... WHERE Email=@Identifier OR FullName=@Identifier`), optionally `UpdatePasswordHash` if legacy SHA-256, `CreateSession` (`UPDATE UserSessions SET IsCurrentSession=0 ...; INSERT INTO UserSessions ... SELECT SCOPE_IDENTITY()`), and `AuditRepository.InsertLog`.
7. **Tables affected:** Reads `Users`, `Roles`; Writes `UserSessions`, `AuditLogs` (and `Users` if upgrading hash).
8. **Concepts:** Web Forms `OnClick`, `Page.IsValid`, `RequiredFieldValidator`, PBKDF2-SHA256 + constant-time `FixedTimeEquals`, SQL session tracking, ASP.NET `Session`, Audit logging.
9. **Expected output (per code):** Valid credentials redirect (`~/Default.aspx`) with active session; invalid/inactive accounts display `"Access Denied: Invalid credentials or inactive account."` (`lblLoginError`) and log `LOGIN_FAILED`.
10. **What to say:** *"When I click Sign In, `btnSignIn_Click` fetches the user + role with Dapper, verifies the PBKDF2-SHA256 password hash in constant time, inserts an active row into `UserSessions`, saves session state, logs `USER_LOGIN` in `AuditLogs`, and redirects to the Dashboard."*

---

## 2. Forgot Password
1. **Screen to open:** `/ForgotPassword.aspx`
2. **Buttons / Controls:** `txtEmail` (L216), `btnReset` (`ValidationGroup="RequestToken"`, `OnClick="btnReset_Click"`, L245); then `txtResetToken` (L230), `txtNewPassword` (L237), `btnConfirmReset` (`OnClick="btnConfirmReset_Click"`, L240)
3. **Frontend file:** `ForgotPassword.aspx` (L212–246)
4. **C# Handlers:** `btnReset_Click` (L28–68), `TrySendResetEmail` (L102–135), `btnConfirmReset_Click` (L70–100) in `ForgotPassword.aspx.cs`
5. **Repositories:** `UserRepository` (`GetByEmailOrName`, `SavePasswordResetToken`, `GetByResetToken`, `UpdatePasswordHash`), `AuditRepository`
6. **SQL Queries:** `UPDATE dbo.Users SET ResetToken=@Token, ResetTokenExpiry=@Expiry WHERE UserID=@UserID`; `SELECT TOP 1 ... WHERE Email=@Email AND ResetToken=@Token AND ResetTokenExpiry > GETUTCDATE()`; `UPDATE Users SET PasswordHash=@PasswordHash, ResetToken=NULL, ResetTokenExpiry=NULL`.
7. **Tables affected:** `Users`, `AuditLogs`
8. **Concepts:** `RandomNumberGenerator` (18-byte token), `ValidationGroup`, `RegularExpressionValidator`, UTC token expiry (`GETUTCDATE()`), SMTP `SmtpClient` with offline fallback.
9. **Expected output:** Generates 30-minute token; emails via SMTP if `SmtpHost` is set, or pre-fills `txtResetToken` locally (`L65–66`). Updating password clears token and displays success message.
10. **What to say:** *"Our recovery flow uses a CSPRNG 18-byte token with a 30-minute UTC expiry stored in `Users`. If `SmtpHost` isn't configured in `Web.config`, it gracefully falls back to local token pre-fill for demo verification."*

---

## 3. Global Search Bar (Complete Frontend-to-DB-to-UI Trace)
1. **Screen to open:** Any authenticated page (located in the top header of `Site.Master`)
2. **Control:** `<input type="text" id="txtGlobalSearch" ... oninput="netraGlobalSearch(this.value)" onkeydown="..." />` (`Site.Master`, L315) and results container `<div id="globalSearchDropdown">` (L316)
3. **Frontend trace (`Site.Master`, L315, L340–390):**
   - **Keystroke (`oninput`):** Calls `window.netraGlobalSearch(this.value)` (L343).
   - **Debounce:** Clears previous `searchTimer`, hides dropdown if empty, and schedules `setTimeout(..., 200)` (L344–350) so rapid typing doesn't spam the server.
   - **HTTP AJAX Call:** Fires `fetch('GlobalSearchHandler.ashx?q=' + encodeURIComponent(val.trim()))` (L351).
   - **Enter Key Fallback (L315):** Pressing Enter cancels submit (`event.preventDefault()`) and navigates directly to `CrimeCases.aspx?q=<encoded>`.
4. **C# Backend Handler:** `GlobalSearchHandler.ProcessRequest(HttpContext context)` in `GlobalSearchHandler.ashx.cs` (L12–53), implementing `IHttpHandler, IReadOnlySessionState` (L10).
   - Checks `context.Session["UserId"] != null` (returns HTTP `401` JSON if unauthenticated, L16–21).
   - Reads `context.Request.QueryString["q"]` (L23).
5. **Repositories called (`L30–50`):** `CaseRepository.GetCases(search: q).Take(6)` and `PersonRepository.GetPersons(search: q).Take(6)`.
6. **SQL Queries:**
   - Cases: `SELECT c.*, s.StatusName, u.FullName ... FROM CrimeCases c ... WHERE (@Search IS NULL OR c.CaseNumber LIKE @SearchLike OR c.Title LIKE @SearchLike OR c.Description LIKE @SearchLike OR c.LocationSector LIKE @SearchLike)` (`CaseRepository.cs` L27).
   - Persons: `SELECT * FROM dbo.Persons WHERE (@Search IS NULL OR FullName LIKE @SearchLike OR Alias LIKE @SearchLike OR NationalID LIKE @SearchLike OR LastKnownLocation LIKE @SearchLike)` (`PersonRepository.cs` L17).
7. **Tables affected:** Reads `CrimeCases`, `CaseStatuses`, `Users`, `Persons`.
8. **Result Formatting & XSS-Safe Display:** C# projects anonymous objects with `url` (`CrimeCases.aspx?q=...` and `PersonProfile.aspx?id=...`) and writes JSON via `JsonConvert.SerializeObject(new { cases, persons })` (L52). Browser JS parses JSON (L352), escapes every field with `escapeHtml(s)` (L381–385), injects grouped `CRIME CASES` and `PERSONS` links into `#globalSearchDropdown`, and shows the dropdown (L375–376). Clicking outside closes it (L386–389).
9. **Expected output:** Up to 6 matching cases and 6 matching persons appear instantaneously below the search box.
10. **What to say:** *"Typing in `#txtGlobalSearch` in `Site.Master` debounces 200 ms and calls `GlobalSearchHandler.ashx` via `fetch()`. That `IHttpHandler` checks `Session`, queries `CaseRepository` and `PersonRepository` with SQL `LIKE`, returns JSON, and `Site.Master` renders XSS-escaped deep links."*

---

## 4. Dashboard
1. **Screen to open:** `/Default.aspx`
2. **Controls:** Automatic load (KPI cards, `trendChart`, `typeChart`, `districtChart`, `rptDistricts` L97, `rptRecentAlerts` L112)
3. **Frontend file:** `Default.aspx` (L80–216)
4. **C# Method:** `Default.Page_Load` in `Default.aspx.cs` (L25–55)
5. **Repositories:** `CaseRepository`, `AlertRepository`
6. **SQL Queries:** `GetDashboardKpis()` (single `SELECT` with 6 `COUNT(*)` subqueries), `GetMonthlyCaseSeries(6)` (`FORMAT(IncidentDate, 'yyyy-MM') GROUP BY`), `GetCasesByCategory()`, `GetCasesByDistrict()`, `AlertRepository.GetAlerts()`.
7. **Tables read:** `CrimeCases`, `CaseStatuses`, `Alerts`, `Persons`.
8. **Concepts:** Inheritance (`BaseAuthenticatedPage`), Encapsulation (`private set`), `Newtonsoft.Json`, Chart.js `4.4.3`, `Repeater` binding.
9. **Expected output:** 6 live KPI counters, 3 interactive Chart.js charts (Line, Doughnut, Bar), top 5 districts, and 4 recent alerts.
10. **What to say:** *"`Default.aspx.cs` executes a single round-trip KPI query plus category/district/monthly aggregations, serializes them with `Newtonsoft.Json`, and passes them into Chart.js `4.4.3`."*

---

## 5. Register Case
1. **Screen to open:** `/RegisterCase.aspx`
2. **Controls:** `txtCaseNumber`, `ddlCrimeType`, `txtTitle`, `txtIncidentDate`, `txtIncidentTime`, `ddlSeverity`, `ddlCaseStatus`, `txtSummary`, `ddlInvestigator`, `txtModus`, `txtNotes`, `ddlDistrict`, `txtAddress`, `txtLat`, `txtLng`, `txtVictim`, `txtSuspect`, `fileUpload`, `btnRegister` (`OnClick="btnRegister_Click"`, L177), `btnSaveDraft` (L176)
3. **Frontend file:** `RegisterCase.aspx` (L37–178)
4. **C# Method:** `btnRegister_Click` / `btnSaveDraft_Click` → `PersistCase(bool overridePendingStatus)` (`RegisterCase.aspx.cs`, L48–176)
5. **Repositories:** `CaseRepository`, `PersonRepository`, `AlertRepository`, `AuditRepository`
6. **SQL Queries:** `GetByCaseNumber` (duplicate guard), `CreateCase` (`INSERT INTO CrimeCases ... SELECT SCOPE_IDENTITY()`), `AddCaseNote`, `GetPersons` / `CreatePerson` / `LinkPersonToCase`, conditional `CreateAlert`, and `AuditRepository.InsertLog`.
7. **Tables affected:** `CrimeCases`, `CaseNotes`, `Persons`, `CasePersons`, optionally `Alerts`, `AuditLogs` (+ local file write to `~/App_Data/Uploads`).
8. **Concepts:** `RequiredFieldValidator`, `Page.IsValid`, `Path.GetFileName`, `CultureInfo.InvariantCulture`, `SCOPE_IDENTITY()`, auto-alert escalation.
9. **Expected output:** Saves case, attaches file note, links suspect/victim, auto-creates an Alert if `High`/`Critical`, logs `CASE_CREATED`, and shows `✅ Crime Case ... saved`.
10. **What to say:** *"Registering a case validates required fields, handles duplicate case numbers, inserts the case via `CaseRepository`, uploads any evidence to `App_Data/Uploads`, links or creates Victim/Suspect rows in `CasePersons`, and auto-generates an `Alert` if severity is High or Critical."*

---

## 6. Crime Case Management (`CrimeCases` + `InvestigationWorkspace`)
1. **Screens:** `/CrimeCases.aspx` and `/InvestigationWorkspace.aspx`
2. **Controls:**
   - `CrimeCases.aspx`: Filters (`txtSearch`, `ddlCrimeType`, `ddlDistrict`, `ddlStatus`, `ddlSeverity`, `btnFilter` L106, `btnReset` L107), `rptCases` (`OnItemCommand="rptCases_ItemCommand"`, L128), `btnUpdateStatus` (L52), `btnAddNote` (L73).
   - `InvestigationWorkspace.aspx`: `ddlSelectCase` (`AutoPostBack="true"`, L31), `btnSaveStatus` (L33), `btnUpdateSummary` (L47), `btnPostNote` (L56), `btnUploadEvidence` (L105).
3. **Frontend files:** `CrimeCases.aspx`, `InvestigationWorkspace.aspx`
4. **C# Methods:** `BindCases`, `rptCases_ItemCommand`, `btnUpdateStatus_Click`, `btnAddNote_Click` (`CrimeCases.aspx.cs`); `LoadWorkspace`, `btnSaveStatus_Click`, `btnUpdateSummary_Click`, `btnPostNote_Click`, `btnUploadEvidence_Click` (`InvestigationWorkspace.aspx.cs`).
5. **Repositories:** `CaseRepository`, `PersonRepository`, `AuditRepository`
6. **SQL Queries:** `GetCases(...)`, `GetById`, `UpdateCaseStatus`, `UpdateCase`, `GetCaseNotes`, `AddCaseNote`, `GetPersonsForCase`.
7. **Tables affected:** `CrimeCases`, `CaseStatuses`, `CaseNotes`, `CasePersons`, `Persons`, `Users`, `AuditLogs`.
8. **Concepts:** `Repeater.ItemCommand`, `HiddenField` state persistence, `AutoPostBack`, Leaflet mini-map, file upload.
9. **Expected output:** Filters case table, opens drawer or full workspace with GIS pin, saves status/summary/notes/evidence to `NetraDB`.
10. **What to say:** *"On `CrimeCases.aspx`, clicking Inspect fires `rptCases_ItemCommand`, stores `CaseID` in a `HiddenField`, and lets investigators update statuses or add `CaseNotes`. `InvestigationWorkspace.aspx` extends this with a Leaflet pin map and evidence attachment."*

---

## 7. Persons Directory
1. **Screen:** `/PersonsDirectory.aspx`
2. **Controls:** `txtSearchQuery` (L37), `ddlRiskFilter` (L38), `btnSearch` (L45), `btnReset` (L46), modal inputs `txtNewFullName`..`txtNewNotes` (L93–126), `btnSavePerson` (`OnClick="btnSavePerson_Click"`, L130)
3. **Frontend file:** `PersonsDirectory.aspx` (L37–131)
4. **C# Methods:** `BindPersons` (L18–24), `btnSearch_Click` (L26), `btnSavePerson_Click` (L38–76) in `PersonsDirectory.aspx.cs`
5. **Repositories:** `PersonRepository`, `AuditRepository`
6. **SQL Queries:** `GetPersons(search, riskLevel)` and `CreatePerson(...)` (`INSERT INTO dbo.Persons ... SELECT SCOPE_IDENTITY()`).
7. **Tables affected:** `Persons`, `AuditLogs`
8. **Concepts:** Parameterized `LIKE` search, `DateTime.TryParse`, XSS-safe `Repeater` binding, CSS badge helper (`GetRiskCss`).
9. **Expected output:** Displays filtered suspect cards and adds new person records immediately.
10. **What to say:** *"Here in `PersonsDirectory.aspx`, I can search by name, alias, national ID, or location, or add a new person via `btnSavePerson_Click` which inserts into `Persons` and writes `PERSON_CREATED` to `AuditLogs`."*

---

## 8. Person Profile
1. **Screen:** `/PersonProfile.aspx?id=1`
2. **Controls:** `hfPersonId` (L30), `ddlLinkCase` (L75), `ddlCaseRole` (L76), `btnLinkCase` (L82); `ddlAssociatePerson` (L113), `txtRelationshipType` (L114), `btnAddAssociate` (L115)
3. **Frontend file:** `PersonProfile.aspx`
4. **C# Methods:** `Page_Load`, `LoadProfile`, `btnLinkCase_Click` (L77), `btnAddAssociate_Click` (L86) in `PersonProfile.aspx.cs`
5. **Repositories:** `PersonRepository`, `CaseRepository`, `AuditRepository`
6. **SQL Queries:** `GetById`, `GetCasesForPerson` (3-table join), `GetRelationshipsForPerson` (self-join on `Persons`), `LinkPersonToCase` (`IF NOT EXISTS INSERT INTO CasePersons`), `AddRelationship` (`INSERT INTO PersonRelationships`).
7. **Tables affected:** `Persons`, `CasePersons`, `CrimeCases`, `PersonRelationships`, `AuditLogs`.
8. **Concepts:** Many-to-many junction table (`CasePersons`), self-referencing relationships, `HiddenField` view state persistence across PostBacks.
9. **Expected output:** Shows full dossier, linked cases, associates, and refreshes immediately when adding links.
10. **What to say:** *"Using `PersonProfile.aspx`, `hfPersonId` retains the selected person across postbacks so investigators can link them to existing cases (`CasePersons`) or record criminal associates (`PersonRelationships`)."*

---

## 9. Crime Map
1. **Screen:** `/CrimeMap.aspx`
2. **Controls:** Client dropdowns `#ddlTimeframe`, `#ddlDistrict`, `#ddlCrimeType` calling JS `filterMapMarkers()`, plus Leaflet container `#mapContainer`.
3. **Frontend file:** `CrimeMap.aspx` (L4–5 Leaflet `1.9.4`, L110–166 JS map rendering & filtering)
4. **C# Method:** `CrimeMap.Page_Load` in `CrimeMap.aspx.cs` (L13–43)
5. **Repository:** `CaseRepository.GetGeocodedCases()`
6. **SQL Query:** `SELECT c.*, s.StatusName, u.FullName AS AssignedOfficerName FROM dbo.CrimeCases c INNER JOIN dbo.CaseStatuses s ... LEFT JOIN dbo.Users u ... ORDER BY c.IncidentDate DESC`.
7. **Tables read:** `CrimeCases`, `CaseStatuses`, `Users`.
8. **Concepts:** `JsonConvert.SerializeObject`, `DECIMAL(9,6)` coordinates with deterministic Bengaluru fallback offset, Leaflet.js + CartoDB `dark_all` tiles, XSS-safe popup `escHtml`.
9. **Expected output:** Dark GIS map showing severity-colored pins, live active/critical counters, and popups linking to `InvestigationWorkspace.aspx?caseId=...`.
10. **What to say:** *"`CrimeMap.aspx.cs` queries all cases via `CaseRepository.GetGeocodedCases()`, serializes `CasesGeoJson` once on load, and Leaflet `1.9.4` filters pins dynamically by timeframe, district, and crime type on the client."*

---

## 10. Analytics
1. **Screen:** `/Analytics.aspx`
2. **Controls:** `ddlDateRange`, `ddlDistrict`, `ddlCategory`, `ddlSeverity`, `btnApply` (`OnClick="btnApply_Click"`, L59), canvases `#chartTrend`, `#chartDistribution`, `#chartSeverity`
3. **Frontend file:** `Analytics.aspx` (L33–160)
4. **C# Methods:** `PopulateFilters` (L38), `btnApply_Click` (L56), `LoadAnalytics` (L61–122) in `Analytics.aspx.cs`
5. **Repository:** `CaseRepository` (`GetCasesByDistrict`, `GetCasesByCategory`, `GetCases(...)`)
6. **SQL Queries:** Parameterized filtered `GetCases` + category/district `GROUP BY`.
7. **Tables read:** `CrimeCases`, `CaseStatuses`, `Users`.
8. **Concepts:** LINQ `GroupBy`/`OrderByDescending`/`Count`, percentage share calculation, Chart.js serialization (`TrendLabelsJson`, `CategoryLabelsJson`, `SeverityLabelsJson`).
9. **Expected output:** Filtered KPI summary (`FilteredCount`, `AvgPerDay`, `TopCrimeType`, `TopDistrict`), 3 Chart.js graphs, and generated text insights.
10. **What to say:** *"Clicking Apply Filters runs a filtered `CaseRepository.GetCases` query, aggregates daily trends, categories, and severities with LINQ in `LoadAnalytics()`, and draws three interactive Chart.js visualizations."*

---

## 11. Risk Analysis
1. **Screen:** `/RiskAnalysis.aspx`
2. **Controls:** `rptDistrictRisks` (L51), `rptAnomalyAlerts` (L68), `btnExportRiskCsv` (`OnClick="btnExportRiskCsv_Click"`, L31)
3. **Frontend file:** `RiskAnalysis.aspx`
4. **C# Methods:** `ComputeDistrictRisks` (L30–56), `BindRiskData` (L58–66), `btnExportRiskCsv_Click` (L68–85) in `RiskAnalysis.aspx.cs`
5. **Repositories:** `CaseRepository`, `AlertRepository`, `AuditRepository`
6. **SQL Queries:** `CaseRepository.GetCases()`, `AlertRepository.GetAlerts()`, `AuditRepository.InsertLog`.
7. **Tables affected:** Reads `CrimeCases`, `CaseStatuses`, `Users`, `Alerts`; Writes `AuditLogs`.
8. **Concepts:** Heuristic risk formula `Math.Min(100, 25 + crit*25 + high*15 + total*5)`, LINQ grouping, `text/csv` HTTP attachment download, audit logging (`RISK_EXPORT_CSV`).
9. **Expected output:** Ranked district risk table (`CRITICAL`/`ELEVATED`/`MODERATE`), recent anomaly alerts, and downloadable `Netra_RiskAnalysis.csv`.
10. **What to say:** *"`RiskAnalysis.aspx.cs` groups cases by district using LINQ, computes a weighted severity score capped at 100, and lets analysts export `Netra_RiskAnalysis.csv` while recording the export in `AuditLogs`."*

---

## 12. Network Analysis
1. **Screen:** `/NetworkAnalysis.aspx`
2. **Controls:** `ddlPerson1` (L37), `ddlPerson2` (L38), `txtRelType` (L39), `btnAddEdge` (`OnClick="btnAddEdge_Click"`, L40), SVG graph rendered in JS (`renderNetworkSvg`, L123–156)
3. **Frontend file:** `NetworkAnalysis.aspx` (L37–177)
4. **C# Methods:** `BindPersonDropdowns` (L26), `btnAddEdge_Click` (L40), `BuildGraph` (L60–128) in `NetworkAnalysis.aspx.cs`
5. **Repositories:** `PersonRepository`, `CaseRepository`, `AuditRepository`
6. **SQL Queries:** `GetPersons`, `GetAllRelationships`, `GetAllCasePersonLinks`, `GetCases`, `AddRelationship` (`INSERT INTO PersonRelationships`), `InsertLog`.
7. **Tables affected:** Reads `Persons`, `PersonRelationships`, `CasePersons`, `CrimeCases`; Writes `PersonRelationships`, `AuditLogs`.
8. **Concepts:** Graph nodes & edges modeling (`P_<id>`, `C_<id>`), `HashSet<int>`, JSON serialization, dynamic client SVG rendering + XSS escaping (`esc()`).
9. **Expected output:** Interactive network graph showing Persons (cyan circles) and Cases (red squares) connected by edges; clicking a node populates the inspector sidebar.
10. **What to say:** *"Here `NetworkAnalysis.aspx.cs` gathers all persons, `PersonRelationships`, and `CasePersons` links into `GraphJson`, renders an interactive SVG graph, and lets investigators create new relationship edges directly into SQL Server."*

---

## 13. Image Investigation
1. **Screen:** `/ImageInvestigation.aspx`
2. **Controls:** `fuImage` (`FileUpload`, L27), `ddlCaseLink` (L30), `txtForensicNotes` (L33), `btnAnalyzeImage` (`OnClick="btnAnalyzeImage_Click"`, L35)
3. **Frontend file:** `ImageInvestigation.aspx` (L27–50)
4. **C# Methods:** `btnAnalyzeImage_Click` (L32–121), `ReadAsciiProperty` (L123), `ReadGpsCoordinate` (L131), `ReadRational` (L147) in `ImageInvestigation.aspx.cs`
5. **Repositories:** `CaseRepository` (`AddCaseNote`), `AuditRepository` (`IMAGE_ANALYZED`)
6. **SQL Queries:** `INSERT INTO dbo.CaseNotes ...`, `INSERT INTO dbo.AuditLogs ...`.
7. **Tables affected:** `CaseNotes` (if `ddlCaseLink > 0`), `AuditLogs` (+ binary saved in `~/App_Data/Uploads`).
8. **Concepts:** Extension whitelisting, `SHA256` hashing, `MemoryStream` + `using` disposal, GDI+ EXIF binary tag parsing (`0x010F`, `0x0110`, `0x9003`, 24-byte GPS rational DMS conversion), Base64 preview.
9. **Expected output:** Displays preview, dimensions, SHA-256 hash, camera make/model, EXIF timestamp, and GPS coordinates; appends `[IMAGE FORENSICS]` note if linked to a case.
10. **What to say:** *"`ImageInvestigation.aspx.cs` validates image extensions, computes a SHA-256 digest for integrity, decodes EXIF camera/timestamp/GPS tags directly from binary `PropertyItem` bytes using GDI+, and optionally logs the forensic report to `CaseNotes`."*

---

## 14. AI Assistant
1. **Screen:** `/AIAssistant.aspx`
2. **Controls:** Prompt input + Send button triggering JS `fetch('AIAssistantHandler.ashx', { method: 'POST', ... })` (`AIAssistant.aspx`, L76–89)
3. **Frontend file:** `AIAssistant.aspx` (L60–91)
4. **C# Handler:** `AIAssistantHandler.ProcessRequest` (`AIAssistantHandler.ashx.cs`, L26–118) + `BuildFallbackBriefing` (L120–160)
5. **Repositories:** `CaseRepository`, `AlertRepository`, `PersonRepository`, `AuditRepository`
6. **SQL Queries:** `GetDashboardKpis()`, `GetCases(search: prompt)`, `GetPersons(search: prompt)`, `GetAlerts(unreadOnly: true)`, `AuditRepository.InsertLog` (`AI_ASSISTANT_QUERY`).
7. **Tables affected:** Reads `CrimeCases`, `CaseStatuses`, `Users`, `Persons`, `Alerts`; Writes `AuditLogs`.
8. **Concepts:** `IHttpHandler`, `IReadOnlySessionState`, `static readonly HttpClient`, `Newtonsoft.Json`, Bearer auth to OpenAI-compatible endpoint, graceful fallback, XSS-safe `.textContent` rendering.
9. **Expected output:** Returns `{ reply, mode }` JSON—using LLM + live DB context if `AIAssistantApiKey` is set, or `"Live NetraDB Fallback"` otherwise.
10. **What to say:** *"`AIAssistant.aspx` posts JSON via `fetch()` to `AIAssistantHandler.ashx`, which builds a live SQL snapshot from `NetraDB`. If an OpenAI key is configured it queries the LLM with that context; otherwise it gracefully falls back to a deterministic database briefing."*

---

## 15. Bulk Data Import
1. **Screen:** `/BulkDataImport.aspx`
2. **Controls:** `ddlImportType` (L25: `CrimeCases`/`Persons`), `fuCsvFile` (L32), `btnProcessImport` (`OnClick="btnProcessImport_Click"`, L34), `rptImportHistory` (L58)
3. **Frontend file:** `BulkDataImport.aspx`
4. **C# Methods:** `btnProcessImport_Click` (L29–162), `ParseCsvLine` (L171–195), `IsHeaderRow` (L164) in `BulkDataImport.aspx.cs`
5. **Repositories:** `CaseRepository`, `PersonRepository`, `SettingsRepository`, `AuditRepository`
6. **SQL Queries:** Transactional `CreateCase(..., conn, tx)` / `CreatePerson(..., conn, tx)`, `SettingsRepository.LogBulkImport` (`INSERT INTO BulkDataImports`), `GetBulkImportHistory`, `InsertLog`.
7. **Tables affected:** `CrimeCases` or `Persons`, `BulkDataImports`, `AuditLogs` (+ file saved in `~/App_Data/Uploads`).
8. **Concepts:** ADO.NET `IDbTransaction` (`BeginTransaction` / `Commit` / `Rollback`), custom quoted-CSV parser state machine, extension check (`.csv`), nested error handling.
9. **Expected output:** Inserts parsed CSV rows inside a SQL transaction, displays inserted/failed counts, and appends a history row to `BulkDataImports`.
10. **What to say:** *"Uploading a `.csv` file runs `btnProcessImport_Click`, which parses quoted lines via `ParseCsvLine`, executes inserts inside `conn.BeginTransaction()`, commits or rolls back safely, and logs batch stats in `BulkDataImports`."*

---

## 16. Report Generation
1. **Screen:** `/Reports.aspx`
2. **Controls:** `ddlReportType` (`CrimeCases`/`Persons`/`AuditLogs`, L24), `txtFromDate` (L32), `txtToDate` (L36), `btnPreview` (L38), `btnDownloadCsv` (L39), `gvReport` (`GridView`, L48)
3. **Frontend file:** `Reports.aspx`
4. **C# Methods:** `BuildReportTable` (L22–83), `BindPreview` (L85–92), `btnDownloadCsv_Click` (L99–119) in `Reports.aspx.cs`
5. **Repositories:** `CaseRepository`, `PersonRepository`, `AuditRepository`
6. **SQL Queries:** `GetCases(fromDate, toDate)`, `GetPersons()`, `GetLogs(..., pageSize: 2000)`.
7. **Tables affected:** Reads `CrimeCases`/`Persons`/`AuditLogs`; Writes `AuditLogs` (`REPORT_CSV_DOWNLOADED`).
8. **Concepts:** In-memory `DataTable` construction, `GridView` `AutoGenerateColumns="true"`, RFC 4180 CSV quote escaping, HTTP `Content-Disposition: attachment` response stream.
9. **Expected output:** Displays live preview grid or downloads `Netra_<Type>_yyyyMMdd_HHmm.csv`.
10. **What to say:** *"`Reports.aspx.cs` transforms Dapper query results into an ADO.NET `DataTable` so the same helper powers both the on-screen `GridView` preview and the downloadable escaped CSV stream."*

---

## 17. User Management (Admin Only)
1. **Screen:** `/UserManagement.aspx`
2. **Controls:** `rptUsers` (`OnItemCommand="rptUsers_ItemCommand"`, L70), `hfEditUserId` (L114), modal fields `txtModalFullName`..`txtModalPassword` (L117–129), `btnSaveUser` (L133)
3. **Frontend file:** `UserManagement.aspx`
4. **C# Methods:** `Page_Load` (`RequireRole("Administrator", "Admin")`, L16), `btnSaveUser_Click` (L51–115), `rptUsers_ItemCommand` (L117–139) in `UserManagement.aspx.cs`
5. **Repositories:** `UserRepository`, `AuditRepository`
6. **SQL Queries:** `GetAllRoles`, `GetAllUsers`, `CreateUser` (also inserts default `UserPreferences` & `NotificationPreferences`), `UpdateUserAdmin`, `UpdatePasswordHash`, `SetUserActiveStatus` (also revokes `UserSessions` when `isActive=false`).
7. **Tables affected:** `Users`, `Roles`, `UserPreferences`, `NotificationPreferences`, `UserSessions`, `AuditLogs`.
8. **Concepts:** RBAC enforcement, PBKDF2 hashing on create/reset, self-deactivation guard (`targetUserId == CurrentUserId`, L124), soft-delete + cascading session revocation.
9. **Expected output:** Non-admins are redirected with `UNAUTHORIZED_ACCESS`; admins can create/edit staff and toggle active status safely.
10. **What to say:** *"`UserManagement.aspx` immediately enforces `RequireRole(\"Administrator\", \"Admin\")`, hashes new passwords with PBKDF2-SHA256, prevents admins from deactivating themselves, and revokes all active `UserSessions` if a user is deactivated."*

---

## 18. Audit Logs
1. **Screen:** `/AuditLogs.aspx`
2. **Controls:** `txtSearch` (L47), `ddlDateRange` (L51), `ddlModule` (L60), `txtActionFilter` (L74), `btnFilter` (L76), `btnResetFilters` (L77), `btnPrev` (L121), `btnNext` (L123), `btnExportCsv` (L39), `hfPage` (L120)
3. **Frontend file:** `AuditLogs.aspx`
4. **C# Methods:** `BindLogs(int page)` (L32–63), `btnPrev_Click` (L79), `btnNext_Click` (L85), `btnExportCsv_Click` (L91–110) in `AuditLogs.aspx.cs`
5. **Repository:** `AuditRepository` (`GetLogs`)
6. **SQL Query:** `COUNT(*)` + `SELECT l.*, COALESCE(u.FullName, 'System') AS UserName FROM dbo.AuditLogs l LEFT JOIN dbo.Users u ... ORDER BY l.Timestamp DESC, l.LogID DESC OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY` (`PageSize = 25`).
7. **Tables affected:** Reads `AuditLogs`, `Users`; Writes `AuditLogs` on CSV export (`AUDIT_EXPORT_CSV`).
8. **Concepts:** Server-side `OFFSET/FETCH` pagination, `out int totalCount`, `Math.Ceiling`, `HiddenField` page state, failure action badge highlighting (`IsFailureAction`).
9. **Expected output:** Shows 25 audit rows per page with Prev/Next navigation and optional CSV export.
10. **What to say:** *"Audit logs scale via SQL Server `OFFSET/FETCH` pagination (`PageSize = 25`) and `LEFT JOIN Users` so even anonymous `LOGIN_FAILED` events appear cleanly under `'System'`."*

---

## 19. Settings Suite (Profile, Security, Notifications, Appearance, System Preferences)
1. **Screens & Files:**
   - **Profile (`Settings.aspx` / `.cs`):** `txtFullName` (L43), `txtEmailAddress` (L49), `txtDepartment` (L61), `btnSaveChanges` (`ValidationGroup="SettingsGroup"`, L66), `btnLogout` (`CausesValidation="false"`, L32) → `UserRepository.UpdateUserProfile` / `RevokeSession`.
   - **Security (`SecuritySettings.aspx` / `.cs`):** `txtCurrentPassword`, `txtNewPassword`, `txtConfirmPassword`, `btnChangePassword` (L50), `chkTwoFactor`, `ddlTwoFactorMethod`, `btnSave2FA` (L64), `rptSessions` (`OnItemCommand="rptSessions_ItemCommand"`, L74), `btnRevokeOthers` (L71) → `UserRepository.UpdatePasswordHash` (PBKDF2), `UpdateTwoFactorSettings`, `RevokeSession`, `RevokeAllOtherSessions`.
   - **Notifications (`NotificationSettings.aspx` / `.cs`):** 7 checkboxes + `ddlEmailFrequency` (L34–45) → `SettingsRepository.SaveNotificationPreferences` (`IF EXISTS` upsert).
   - **Appearance (`AppearanceSettings.aspx` / `.cs`):** `ddlAppTheme`, `ddlAccentColor`, `ddlDisplayDensity`, 3 checkboxes, `btnSaveAppearance` (L61) → `SettingsRepository.SaveAppearancePreferences` + sets CSS `--netra-accent`.
   - **System Preferences (`SystemPreferences.aspx` / `.cs`):** 8 dropdowns (`ddlDistrict`..`ddlTimeFormat`, L165–244), `btnSavePreferences` (L261) → `SettingsRepository.SaveSystemPreferences`.
2. **Tables affected:** `Users`, `UserSessions`, `NotificationPreferences`, `UserPreferences`, `AuditLogs`.
3. **Concepts:** `ValidationGroup` isolation, `CausesValidation="false"`, PBKDF2 password verification before update, atomic SQL `IF EXISTS` upsert, `Session` refresh on profile edit, session termination (`Session.Clear` + `Session.Abandon`).
4. **What to say:** *"The 5 Settings modules—which I integrated with `NetraDB`—persist profile edits, verified PBKDF2 password updates, 2FA preferences, live session revocation, notification channels, UI theme/accent, and regional defaults into SQL Server with full audit logging."*
