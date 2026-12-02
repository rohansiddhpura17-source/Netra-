# NETRA — Important Code Locations (Searchable Viva Jump Table)

Use `Ctrl+F` / `Cmd+F` on this table during your viva to jump straight to any concept, feature, file, method, and line number in the repository.

| Concept | Feature | Exact file | Method | Line number | Explanation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Connection String | DB Connectivity | `Web.config` | `<connectionStrings>` | 7–9 | Configures `"NetraDB"` SQL Server LocalDB connection string (`Integrated Security=True`). |
| Factory Pattern / `SqlConnection` | DB Connectivity | `DAL/DbConnectionFactory.cs` | `CreateOpenConnection` | 9–20 | Reads `"NetraDB"`, throws if missing, creates and opens `SqlConnection`. |
| Primary & Foreign Keys | Relational Schema | `NetraDB_Schema.sql` | `CREATE TABLE [CrimeCases]` | 79–95 | Defines `CaseID` PK, `CaseNumber` UNIQUE, `StatusID` FK, `AssignedOfficerID` FK. |
| Many-to-Many Junction Table | Case-Person Links | `NetraDB_Schema.sql` | `CREATE TABLE [CasePersons]` | 123–129 | Resolves M:N relation between `CrimeCases` and `Persons` with `RoleInCase`. |
| Self-Referencing Relationship | Suspect Network | `NetraDB_Schema.sql` | `CREATE TABLE [PersonRelationships]` | 131–139 | Links `Person1ID` and `Person2ID` to `Persons(PersonID)` with `StrengthScore`. |
| 1-to-1 Relationship Constraint | User Settings | `NetraDB_Schema.sql` | `CREATE TABLE [UserPreferences]` | 172–189 | Enforces 1-to-1 user preferences via `UserID ... UNIQUE` FK. |
| Parameterized `JOIN` Query | Case Filtering | `DAL/Repositories/CaseRepository.cs` | `GetCases` | 20–51 | `INNER JOIN CaseStatuses` + `LEFT JOIN Users` with safe `@Search`, `@CrimeType`, `@District` parameters. |
| Single-Query KPI Subqueries | Dashboard KPIs | `DAL/Repositories/CaseRepository.cs` | `GetDashboardKpis` | 195–219 | Fetches all 6 dashboard counts in one SQL round-trip using Dapper `dynamic`. |
| Monthly Zero-Filled Series | Dashboard Trend | `DAL/Repositories/CaseRepository.cs` | `GetMonthlyCaseSeries` | 269–293 | Aggregates `FORMAT(IncidentDate, 'yyyy-MM')` and zero-fills missing months in C#. |
| `SCOPE_IDENTITY()` Return | Register Case | `DAL/Repositories/CaseRepository.cs` | `CreateCase` | 83–117 | Inserts row and returns new `CaseID`; accepts optional `IDbConnection`/`IDbTransaction`. |
| Server-Side `OFFSET/FETCH` | Audit Pagination | `DAL/Repositories/AuditRepository.cs` | `GetLogs` | 30–72 | Runs filtered `COUNT(*)` + paged `OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY`. |
| `LEFT JOIN` + `COALESCE` | Audit Display | `DAL/Repositories/AuditRepository.cs` | `GetLogs` | 45–47 | Preserves anonymous `UserID = NULL` logs and displays `'System'`. |
| Atomic SQL Upsert (`IF EXISTS`) | Notification Prefs | `DAL/Repositories/SettingsRepository.cs` | `SaveNotificationPreferences` | 30–58 | Updates existing preference row or inserts if absent (`IF EXISTS ... UPDATE ... ELSE INSERT`). |
| Duplicate Prevention (`IF NOT EXISTS`) | Link Case to Person | `DAL/Repositories/PersonRepository.cs` | `LinkPersonToCase` | 101–112 | Inserts into `CasePersons` only if `(CaseID, PersonID)` does not already exist. |
| Soft Deactivate + Session Revoke | User Management | `DAL/Repositories/UserRepository.cs` | `SetUserActiveStatus` | 123–133 | Sets `Users.IsActive = 0` and immediately revokes all rows in `UserSessions`. |
| UTC Token Expiry Check | Password Reset | `DAL/Repositories/UserRepository.cs` | `GetByResetToken` | 179–193 | Validates `ResetToken` and `ResetTokenExpiry > GETUTCDATE()` in SQL. |
| Transactions (`Begin`/`Commit`/`Rollback`) | Bulk CSV Import | `BulkDataImport.aspx.cs` | `btnProcessImport_Click` | 60–140 | Executes multi-row CSV inserts inside `conn.BeginTransaction()`, commits or rolls back atomically. |
| Custom CSV Quote Parser | Bulk CSV Import | `BulkDataImport.aspx.cs` | `ParseCsvLine` | 171–195 | Tracks `inQuotes` state so commas inside quoted titles don't split columns. |
| Inheritance + Method Overriding | Page Auth Guard | `Security/BaseAuthenticatedPage.cs` | `OnInit` | 8, 22–40 | Every protected page inherits `BaseAuthenticatedPage`; `override OnInit` runs before `Page_Load`. |
| RBAC Role Enforcement | Admin Access Gate | `Security/BaseAuthenticatedPage.cs` | `RequireRole` | 42–55 | Verifies `Session["Role"]` and logs `UNAUTHORIZED_ACCESS` + redirects if forbidden. |
| Admin-Only Route Guard | User Management | `UserManagement.aspx.cs` | `Page_Load` | 14–16 | Calls `RequireRole("Administrator", "Admin")` at start of `Page_Load`. |
| PBKDF2-SHA256 Hashing | Password Security | `Security/PasswordHasher.cs` | `HashPassword` | 14–32 | Generates 16-byte CSPRNG salt and 100,000-iteration PBKDF2-SHA256 subkey. |
| Constant-Time Comparison | Timing Attack Defense | `Security/PasswordHasher.cs` | `FixedTimeEquals` | 97–108 | Compares hash byte arrays using XOR without early exit. |
| Legacy Hash Auto-Upgrade | Login Security | `Login.aspx.cs` | `btnSignIn_Click` | 36–48 | Verifies legacy SHA-256 hash and transparently upgrades to PBKDF2-SHA256. |
| Session Creation & Initials | Login Workflow | `Login.aspx.cs` | `btnSignIn_Click` | 50–70 | Inserts `UserSessions` row, sets `Session` keys, logs `USER_LOGIN`, redirects cleanly. |
| Audit Logging + Client IP | Security Auditing | `Security/AuditService.cs` | `Log`, `GetClientIp` | 8–32 | Extracts IP (`HTTP_X_FORWARDED_FOR` / `UserHostAddress`) and inserts log safely inside `try/catch`. |
| `HttpOnly` Cookies & Errors | Web Config Security | `Web.config` | `<system.web>` | 24–25 | Sets `<httpCookies httpOnlyCookies="true" />` and `<customErrors mode="RemoteOnly" />`. |
| Application Startup Hooks | Routing & Bundling | `Global.asax.cs` | `Application_Start` | 14–19 | Registers `RouteConfig.RegisterRoutes` and `BundleConfig.RegisterBundles`. |
| Friendly URLs Routing | Clean URLs | `App_Start/RouteConfig.cs` | `RegisterRoutes` | 11–16 | Enables extensionless routing via `EnableFriendlyUrls(RedirectMode.Permanent)`. |
| Master Page Active Menu | Navigation Shell | `Site.Master.cs` | `SetActiveMenu` | 28–113 | Highlights active sidebar `<li>` based on `Request.Url.AbsolutePath`. |
| Live Unread Alert Counter | Top Header Badge | `Site.Master.cs` & `Site.Master` | `Page_Load` | 12–23 / 321–323 | Loads `AlertRepository.GetUnreadCount()` and HTML-encodes via `<%: UnreadAlertCount %>`. |
| Debounced Global Search JS | Global Search Bar | `Site.Master` | `netraGlobalSearch`, `escapeHtml` | 315, 343–390 | Debounces 200 ms, calls `fetch('GlobalSearchHandler.ashx?q=...')`, escapes HTML results. |
| `IHttpHandler` + `IReadOnlySessionState` | Global Search API | `GlobalSearchHandler.ashx.cs` | `ProcessRequest` | 10–56 | Authenticates `Session["UserId"]`, queries top 6 cases & persons, writes JSON. |
| `static readonly HttpClient` + Fallback | AI Assistant API | `AIAssistantHandler.ashx.cs` | `ProcessRequest`, `BuildFallbackBriefing` | 19, 26–160 | Sends live `NetraDB` snapshot to OpenAI API or falls back to local DB briefing. |
| Encapsulation (`private set`) + Chart.js | Intelligence Dashboard | `Default.aspx.cs` & `Default.aspx` | `Page_Load` | 11–55 / 145–213 | Serializes KPI/trend JSON into Chart.js Line, Doughnut, and Bar charts. |
| Auto-Alert on High/Critical Case | Register Case | `RegisterCase.aspx.cs` | `PersistCase` | 143–150 | Automatically creates an `Alerts` record when registered case severity is High or Critical. |
| Validators (`RequiredField`) | Register Case UI | `RegisterCase.aspx` | Form Validators | 52, 59, 66, 96 | Enforces mandatory crime type, title, date, and summary client & server side. |
| `ValidationGroup` & `RegularExpressionValidator` | Forgot Password & Settings | `ForgotPassword.aspx` & `Settings.aspx` | Form Controls | 218–245 / 44–66 | Validates email format and isolates button validation (`CausesValidation="false"`). |
| `Repeater.ItemCommand` & `HiddenField` | Case Management | `CrimeCases.aspx.cs` | `rptCases_ItemCommand` | 92–118 | Handles row Inspect command, saves `CaseID` in `hfSelectedCaseId`, loads notes. |
| Geographic JSON & Fallback Coords | Crime Map | `CrimeMap.aspx.cs` & `CrimeMap.aspx` | `Page_Load` | 13–43 / 155–165 | Serializes coordinates (with deterministic Bengaluru fallback) for Leaflet `1.9.4`. |
| LINQ Aggregation (`GroupBy`) | Crime Analytics | `Analytics.aspx.cs` | `LoadAnalytics` | 61–122 | Groups filtered cases by category, district, severity, and date for Chart.js. |
| Weighted Risk Scoring + CSV Export | Risk & Anomaly | `RiskAnalysis.aspx.cs` | `ComputeDistrictRisks`, `btnExportRiskCsv_Click` | 30–85 | Calculates `Math.Min(100, 25 + crit*25 + high*15 + total*5)` and downloads CSV. |
| `HashSet<int>` + SVG Network Graph | Network Analysis | `NetworkAnalysis.aspx.cs` & `.aspx` | `BuildGraph`, `renderNetworkSvg` | 60–128 / 123–168 | Builds Person + Case graph JSON rendered as interactive SVG `<circle>`/`<rect>`/`<line>`. |
| `SHA256` + GDI+ EXIF GPS Parsing | Image Investigation | `ImageInvestigation.aspx.cs` | `btnAnalyzeImage_Click`, `ReadGpsCoordinate` | 47–152 | Hashes image bytes, decodes EXIF camera/time/GPS tags using `using` disposal. |
| `DataTable` + `GridView` + Escaped CSV | Reports Generator | `Reports.aspx.cs` | `BuildReportTable`, `btnDownloadCsv_Click` | 22–119 | Builds dynamic `DataTable` for preview grid and RFC-escaped CSV export. |
| Self-Deactivation Guard | User Management | `UserManagement.aspx.cs` | `rptUsers_ItemCommand` | 117–139 | Blocks admin from deactivating own active account; audits toggle changes. |
| Password Change & Session Revoke | Security Settings | `SecuritySettings.aspx.cs` | `btnChangePassword_Click`, `btnRevokeOthers_Click` | 35–95 | Verifies current PBKDF2 password, updates hash, toggles 2FA, revokes sessions. |
| Dynamic CSS `--netra-accent` Update | Appearance Settings | `AppearanceSettings.aspx.cs` & `.aspx` | `Page_Load`, `btnSaveAppearance_Click` | 11–44 / 66–70 | Saves `UserPreferences.AccentColor` and applies it to CSS custom property `--netra-accent`. |
