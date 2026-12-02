# NETRA — Top 100 Viva & External Examiner Questions

All **100** questions below are tailored specifically to the verified NETRA ASP.NET Web Forms (`.NET Framework 4.8.1`) codebase.

---

## Section 1: Project Fundamentals & ASP.NET (Q1–Q15)

**Q1. What does NETRA stand for?**  
Neural Threat Intelligence & Response Analytics.

**Q2. What problem does NETRA solve?**  
It centralizes scattered crime cases, suspects, relationships, maps, alerts, and forensic photo metadata into one secure SQL Server system.

**Q3. Why is NETRA called a Decision-Support System instead of an automated policing system?**  
It analyzes and organizes intelligence to help human investigators make decisions—it never decides guilt or triggers automated enforcement.

**Q4. Who are the users (roles) in NETRA?**  
Three roles in `dbo.Roles`: `Administrator`, `Intelligence Analyst`, and `Investigating Officer`.

**Q5. Explain the difference between C#, .NET Framework, ASP.NET, and Web Forms.**  
C# is the programming language; .NET Framework 4.8.1 is the runtime/library platform; ASP.NET is the web framework inside .NET; Web Forms is the `.aspx` event-driven UI model.

**Q6. What is the difference between ASP.NET Web Forms and ASP.NET MVC?**  
Web Forms uses `.aspx` markup, code-behind events (`btnSignIn_Click`), and `ViewState`; MVC separates Models, Views (`.cshtml`), and Controllers without `ViewState`.

**Q7. Why did your team use .NET Framework 4.8.1 Web Forms?**  
Visual Studio offers fast server controls (`Repeater`, `GridView`, `RequiredFieldValidator`), Master Pages, and easy IIS Express local execution on Windows.

**Q8. What is the role of `Global.asax.cs`?**  
`Application_Start` runs once at startup to register FriendlyUrls (`RouteConfig`) and script bundles (`BundleConfig`).

**Q9. What does `RouteConfig.cs` do?**  
Calls `routes.EnableFriendlyUrls(...)` so users can visit extensionless URLs like `/CrimeCases` cleanly.

**Q10. What does `BundleConfig.cs` do?**  
Registers WebForms/MsAjax/Modernizr script bundles and maps jQuery `3.7.0` for ASP.NET `ScriptManager`.

**Q11. Why do `.aspx` pages have three files (`.aspx`, `.aspx.cs`, `.aspx.designer.cs`)?**  
`.aspx` holds HTML/controls, `.aspx.cs` holds developer event code, and `.aspx.designer.cs` holds auto-generated control variable declarations.

**Q12. What is a Master Page (`Site.Master`)?**  
A shared layout template providing the fixed sidebar, topbar, alert counter badge, and global search bar for all content pages.

**Q13. Which third-party frontend visualization libraries does NETRA use?**  
Bootstrap `5.2.3`, jQuery `3.7.0`, Chart.js `4.4.3` (`Default.aspx`, `Analytics.aspx`), and Leaflet.js `1.9.4` + CartoDB tiles (`CrimeMap.aspx`, `InvestigationWorkspace.aspx`).

**Q14. What happens if `AIAssistantApiKey` is left empty in `Web.config`?**  
`AIAssistantHandler.ashx.cs` gracefully falls back to `BuildFallbackBriefing()`, generating a live summary directly from `NetraDB`.

**Q15. Can this Web Forms `.csproj` run natively on macOS?**  
No—`.NET Framework 4.8.1` and `Microsoft.WebApplication.targets` require Windows Visual Studio and IIS Express to build and run.

---

## Section 2: SQL & Database Connectivity — Highest Priority (Q16–Q40)

**Q16. Show me database connectivity in your project.**  
Open `Web.config` (L7–9) for the `"NetraDB"` connection string, then open `DAL/DbConnectionFactory.cs` (L9–20) where `CreateOpenConnection()` creates and opens `new SqlConnection(connSetting.ConnectionString)`.

**Q17. Explain every part of your `Web.config` connection string.**  
`Data Source=(localdb)\MSSQLLocalDB` selects SQL LocalDB; `Initial Catalog=NetraDB` picks the DB; `Integrated Security=True` uses Windows Auth; `MultipleActiveResultSets=True` allows concurrent readers; `TrustServerCertificate=True` trusts local TLS.

**Q18. What is ADO.NET, and which ADO.NET components are actually used in NETRA?**  
ADO.NET is .NET's database access technology. NETRA directly uses `SqlConnection` (`DbConnectionFactory.cs`), `IDbConnection`/`IDbTransaction` (`BulkDataImport.aspx.cs`), and `DataTable`/`DataRow` (`Reports.aspx.cs`).

**Q19. Where are `SqlCommand`, `SqlDataReader`, `SqlDataAdapter`, and `DataSet` in your project?**  
`SqlCommand` and `SqlDataReader` are used internally by Dapper when we call `conn.Query<T>()`/`Execute()`. We do **not** use `SqlDataAdapter` or `DataSet`.

**Q20. Why did you use Dapper (`2.1.35`)?**  
Dapper is a lightweight micro-ORM extending `IDbConnection`: it avoids writing repetitive `SqlDataReader` mapping loops while letting us write fast, exact parameterized T-SQL.

**Q21. Show me a Primary Key and Foreign Key in `NetraDB_Schema.sql`.**  
In `NetraDB_Schema.sql` lines 79–95 (`CrimeCases`): `CaseID INT IDENTITY(1,1) PRIMARY KEY` is the PK; `StatusID INT NOT NULL FOREIGN KEY REFERENCES [CaseStatuses](StatusID)` and `AssignedOfficerID INT NULL FOREIGN KEY REFERENCES [Users](UserID)` are FKs.

**Q22. How many tables are in `NetraDB`? Name them by group.**  
14 tables: Auth (`Roles`, `Users`, `UserSessions`), Cases (`CaseStatuses`, `CrimeCases`, `CaseNotes`), Persons/Network (`Persons`, `CasePersons`, `PersonRelationships`), Alerts/Settings (`Alerts`, `NotificationPreferences`, `UserPreferences`), Operations (`BulkDataImports`, `AuditLogs`).

**Q23. What is a `UNIQUE` constraint and where did you use it?**  
Ensures no duplicate values exist in a column: used on `Roles.RoleName`, `Users.Email`, `CaseStatuses.StatusName`, `CrimeCases.CaseNumber`, and `UserPreferences.UserID` (enforcing 1-to-1).

**Q24. How is a many-to-many relationship implemented in `NetraDB`?**  
Between `CrimeCases` and `Persons` using the `CasePersons` junction table (`CaseID` FK, `PersonID` FK, `RoleInCase`).

**Q25. How is the suspect relationship graph stored in SQL Server?**  
In `PersonRelationships` (`NetraDB_Schema.sql` L131–139), which has two Foreign Keys (`Person1ID`, `Person2ID`) both referencing `Persons(PersonID)`, plus `RelationshipType` and `StrengthScore`.

**Q26. Explain this SQL query in `CaseRepository.GetCases` (`CaseRepository.cs` L22–34).**  
It joins `CrimeCases` (`c`) with `CaseStatuses` (`s`) via `INNER JOIN` to get `StatusName`, and `Users` (`u`) via `LEFT JOIN` to get `AssignedOfficerName` (even if unassigned), then filters optionally with `(@Param IS NULL OR ...)` parameters.

**Q27. Why did `AuditRepository.GetLogs` use `LEFT JOIN dbo.Users` + `COALESCE` instead of `INNER JOIN`?**  
Because failed login attempts have `UserID = NULL`; `INNER JOIN` would hide security alerts, whereas `LEFT JOIN` + `COALESCE(u.FullName, 'System')` preserves them.

**Q28. How do you prevent SQL Injection in NETRA?**  
Every query in all 6 repositories uses parameterized SQL via Dapper (`new { Identifier = identifier }`), never string concatenation like `"... '" + input + "'"`.

**Q29. Explain how you get the newly inserted ID after `INSERT`.**  
In `CaseRepository.CreateCase` (L90), we append `SELECT CAST(SCOPE_IDENTITY() AS INT);` and call `conn.ExecuteScalar<int>(...)` to safely get the current scope's new identity ID.

**Q30. How does `CaseRepository.GetDashboardKpis()` optimize database calls?**  
Lines 197–218 combine all 6 `COUNT(*)` subqueries (`TotalCases`, `OpenCases`, `ClosedCases`, `HighSeverityCases`, `ActiveAlerts`, `TotalPersons`) into a single SQL round-trip.

**Q31. How does server-side pagination work in `AuditRepository.cs`?**  
Lines 44–50 use `ORDER BY l.Timestamp DESC, l.LogID DESC OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY` together with a `COUNT(*)` query (`PageSize = 25` in `AuditLogs.aspx.cs`).

**Q32. What is an upsert and where do you use it in SQL?**  
`SettingsRepository.SaveNotificationPreferences` (L33–52) checks `IF EXISTS (SELECT 1 FROM NotificationPreferences WHERE UserID = @UserID)`: it runs `UPDATE` if present, otherwise `INSERT`.

**Q33. Why does `CrimeCases` use `DECIMAL(9,6)` for Latitude/Longitude?**  
Fixed-point `DECIMAL(9,6)` keeps exact coordinate precision for Leaflet maps without binary floating-point rounding drift.

**Q34. How are transactions (`Commit` and `Rollback`) implemented in NETRA?**  
In `BulkDataImport.aspx.cs` (L60–140), `conn.BeginTransaction()` opens an `IDbTransaction tx` passed into `CreateCase(..., conn, tx)`. Success calls `tx.Commit()`; an exception triggers `tx.Rollback()`.

**Q35. Why did `NetraDB` choose soft deactivation (`IsActive = 0`) instead of `DELETE FROM Users`?**  
Deleting a user would violate foreign keys in `CrimeCases`, `CaseNotes`, `BulkDataImports`, and erase `AuditLogs` accountability.

**Q36. What does `MultipleActiveResultSets=True` do in the connection string?**  
Permits multiple active commands/result sets on one open `SqlConnection`.

**Q37. Why does `NetraDB_Schema.sql` drop tables in reverse order (L20–33)?**  
Child tables holding Foreign Keys (`UserSessions`, `CaseNotes`, `CasePersons`) must be dropped before parent tables (`CrimeCases`, `Persons`, `Users`, `Roles`).

**Q38. How does `CaseRepository.GetMonthlyCaseSeries(6)` avoid missing months on the dashboard chart?**  
SQL groups existing cases by `FORMAT(IncidentDate, 'yyyy-MM')`, and C# loops backward across the last 6 months (`L284–290`) filling `0` for empty months.

**Q39. How does `UserRepository.GetByResetToken` validate token expiry securely in SQL?**  
Line 187 checks `AND u.ResetTokenExpiry > GETUTCDATE()`, comparing against the server's UTC clock.

**Q40. Explain the role of `DAL/Models/*.cs`.**  
They are Plain Old C# Objects (POCOs) whose property names match SQL column/alias names (like `StatusName`, `AssignedOfficerName`) so Dapper hydrates them automatically.

---

## Section 3: C# & OOP Concepts (Q41–Q65)

**Q41. Show me where inheritance is used in NETRA.**  
`Security/BaseAuthenticatedPage.cs` line 8 (`public class BaseAuthenticatedPage : Page`), inherited by 22 pages such as `Default.aspx.cs` (L9) and `CrimeCases.aspx.cs` (L8).

**Q42. Where have you used method overriding?**  
`Security/BaseAuthenticatedPage.cs` line 22: `protected override void OnInit(EventArgs e)` overrides `Page.OnInit` to enforce session validation before `Page_Load`.

**Q43. Where have you used polymorphism?**  
Runtime polymorphism via `override OnInit` in `BaseAuthenticatedPage`, and interface polymorphism via `IHttpHandler.ProcessRequest` implemented differently in `GlobalSearchHandler` and `AIAssistantHandler`.

**Q44. Where have you used delegates?**  
We did not declare custom `delegate` types manually, because ASP.NET Web Forms event handlers (`btnSignIn_Click` via `EventHandler`) and LINQ lambdas (`c => c.Severity == "High"` via `Func<T, bool>`) use delegates internally.

**Q45. How is encapsulation applied in NETRA?**  
`Default.aspx.cs` (L11–23) exposes `public` KPI properties with `private set`, and `PasswordHasher.cs` hides `SaltSize`, `Iterations`, and `FixedTimeEquals` as `private`.

**Q46. Give an example of abstraction in your codebase.**  
`AuditService.Log()` (`Security/AuditService.cs` L8–20) hides IP extraction, connection opening, and `AuditLogs` insertion behind one simple method call.

**Q47. Did you declare custom `abstract` classes?**  
No—`BaseAuthenticatedPage` is a concrete class (`public class`), though `Page` in .NET inherits `abstract TemplateControl`.

**Q48. Where are interfaces used in NETRA?**  
`GlobalSearchHandler` and `AIAssistantHandler` implement `IHttpHandler` and `IReadOnlySessionState`; transactional repository methods accept `IDbConnection` and `IDbTransaction`. (No custom interfaces are declared.)

**Q49. Did you use `sealed` anywhere in NETRA?**  
Honestly, no—`sealed` is not applied anywhere in the codebase. Utility helpers use `static class` instead, which also cannot be inherited.

**Q50. Did you use custom method overloading?**  
No custom overloads—we used optional default parameters (`existingConn = null, tx = null` in `CaseRepository.CreateCase` L83) and called overloaded .NET methods like `Response.Redirect(url, false)`.

**Q51. How are constructors used in NETRA?**  
Our models and repositories use implicit parameterless constructors with C# object initializers (`new CrimeCase { ... }`), while calling parameterized BCL constructors like `new SqlConnection(...)` and `new Rfc2898DeriveBytes(...)`.

**Q52. Why are `.aspx.cs` classes marked `partial`?**  
`partial class` splits one page class between `.aspx.cs` (developer logic) and `.aspx.designer.cs` (Visual Studio's control declarations).

**Q53. Why is `HttpClient` marked `static readonly` in `AIAssistantHandler.ashx.cs` (L19)?**  
Reusing a single `HttpClient` instance across requests prevents socket exhaustion (`TIME_WAIT` port depletion).

**Q54. Why are `DbConnectionFactory`, `PasswordHasher`, and `AuditService` marked `static class`?**  
They are stateless utilities that hold no per-object instance data, so callers invoke `PasswordHasher.HashPassword(...)` directly.

**Q55. Which generic collections are used in NETRA?**  
`List<T>` (`CaseRepository.GetCases`), `Dictionary<string, int>` (`CaseRepository.GetDashboardKpis`), `HashSet<int>` (`NetworkAnalysis.aspx.cs` L71), and `KeyValuePair<string, int>`.

**Q56. How are Generics used with Dapper?**  
Methods like `conn.Query<CrimeCase>(...)` and `conn.ExecuteScalar<int>(...)` parameterize the exact return type at compile time.

**Q57. Show a real example of LINQ in NETRA.**  
In `RiskAnalysis.aspx.cs` (L35–55), `cases.GroupBy(c => ...).Select(g => ...).OrderByDescending(r => r.RiskScore).ToList()` computes district risk scores cleanly.

**Q58. How does `using` relate to `IDisposable` in NETRA?**  
All unmanaged resources (`SqlConnection`, `SqlTransaction`, `MemoryStream`, `Image`, `Rfc2898DeriveBytes`, `SmtpClient`) implement `IDisposable`; wrapping them in `using` guarantees `Dispose()` closes them even on exceptions.

**Q59. Which access modifiers appear in `BaseAuthenticatedPage.cs` and why?**  
`public` on the class (so pages inherit it), `protected` on `CurrentUserId` and `RequireRole` (accessible only to child pages), and `private` on `RedirectToLogin` (internal only).

**Q60. What is an expression-bodied property (`=>`)?**  
A concise read-only getter—e.g. `protected int CurrentUserId => ...;` (`BaseAuthenticatedPage.cs` L10) or `public bool IsReusable => false;` (`GlobalSearchHandler.ashx.cs` L55).

**Q61. How do events and event handlers work in Web Forms?**  
Controls declare hooks like `OnClick="btnSignIn_Click"` (`Login.aspx` L244); clicking the button posts back and triggers `btnSignIn_Click(object sender, EventArgs e)` in `Login.aspx.cs`.

**Q62. How does `Repeater.OnItemCommand` differ from `Button.OnClick`?**  
Inside repeated rows (`CrimeCases.aspx` L128, `Alerts.aspx` L54, `UserManagement.aspx` L70), `OnItemCommand` identifies *which* row fired via `e.CommandName` and `e.CommandArgument`.

**Q63. Why does `Login.aspx.cs` use `Response.Redirect(..., false)` + `Context.ApplicationInstance.CompleteRequest()`?**  
Passing `false` avoids `Thread.Abort()` (`ThreadAbortException`) while still halting further page processing cleanly.

**Q64. Explain exception handling in `BulkDataImport.aspx.cs`.**  
An inner `try/catch` (L74–125) counts individual bad CSV rows as `failed`, while an outer `try/catch` (L63–139) calls `tx.Rollback()` if a fatal DB error occurs.

**Q65. Why does `AuditService.Log` catch and suppress exceptions (L16–19)?**  
So a transient audit table write glitch never crashes critical workflows like user sign-in or case registration.

---

## Section 4: Architecture, Security & Contributions (Q66–Q80)

**Q66. Why did you use N-tier architecture instead of putting SQL inside `.aspx.cs`?**  
Separating UI (`.aspx.cs`), security (`Security/`), and SQL (`DAL/Repositories/`) makes code reusable across pages, prevents duplicated SQL, and eases maintenance.

**Q67. Explain Authentication vs. Authorization in NETRA.**  
Authentication verifies identity at login (`PasswordHasher.VerifyPassword`); Authorization restricts pages by role (`RequireRole("Administrator", "Admin")` in `UserManagement.aspx.cs` L16).

**Q68. What happens if an admin revokes a session or deactivates a user who is currently logged in?**  
`SetUserActiveStatus` / `RevokeSession` sets `IsActive = 0` in `UserSessions`. On their very next click, `BaseAuthenticatedPage.OnInit` runs `ValidateAndTouchSession`, gets `0` rows, clears `Session`, and redirects to `Login.aspx`.

**Q69. Why use PBKDF2-SHA256 (100,000 iterations + 16-byte salt) instead of plain SHA-256 or MD5?**  
Fast hashes like MD5/SHA-256 can be brute-forced at billions of guesses/sec and cracked with rainbow tables; per-user 16-byte salts stop rainbow tables and 100,000 PBKDF2 rounds slow brute force dramatically.

**Q70. What is `FixedTimeEquals` in `PasswordHasher.cs`?**  
Compares every byte of two hashes with XOR (`diff |= a[i] ^ b[i]`) in constant time so attackers cannot infer matching prefix bytes by timing responses.

**Q71. How does NETRA upgrade legacy unsalted SHA-256 hashes seamlessly?**  
`PasswordHasher.VerifyPassword` (L73–92) detects 64-char hex hashes, verifies them, sets `needsUpgrade = true`, and `Login.aspx.cs` (L43–48) immediately re-hashes and saves PBKDF2-SHA256.

**Q72. Which ASP.NET validation controls are actually used in NETRA?**  
`RequiredFieldValidator` (`Login`, `ForgotPassword`, `RegisterCase`, `Settings`) and `RegularExpressionValidator` (`ForgotPassword`, `Settings`), grouped with `ValidationGroup` and bypassed on non-submit buttons with `CausesValidation="false"`.

**Q73. Why is client-side validation alone insufficient?**  
Browser JS can be disabled or bypassed via curl/DevTools, so server handlers check `if (!Page.IsValid) return;` plus C# length/extension checks.

**Q74. How does NETRA protect file uploads (`ImageInvestigation` & `BulkDataImport`)?**  
Both check extension allowlists (`.jpg/.jpeg/.png/.bmp/.gif` or `.csv`), strip directory paths using `Path.GetFileName()`, and save inside `~/App_Data/Uploads` (blocked from direct HTTP serving by IIS).

**Q75. How does NETRA prevent Cross-Site Scripting (XSS)?**  
`httpOnlyCookies="true"` in `Web.config`, `<%: %>` HTML encoding in Web Forms markup, `escapeHtml()` in `Site.Master`/`NetworkAnalysis`/`CrimeMap`, and `.textContent` in `AIAssistant.aspx`.

**Q76. Why does `Web.config` set `<customErrors mode="RemoteOnly" />`?**  
Developers see detailed errors locally, while remote users never see sensitive stack traces or paths.

**Q77. How does `BaseAuthenticatedPage` handle missing or expired sessions?**  
Checks `Session["UserId"]` & `CurrentSessionId`, calls `ValidateAndTouchSession`, calls `Session.Clear(); Session.Abandon();` if DB validation fails, and redirects to `~/Login.aspx`.

**Q78. How does `AIAssistantHandler.ashx` protect against unauthenticated API calls?**  
Implements `IReadOnlySessionState` and returns HTTP `401` (`{"error":"Unauthorized"}`) immediately at line 30–35 if `context.Session["UserId"] == null`.

**Q79. What did YOU (Rohan Siddhpura) personally contribute? (Git-verified)**  
Out of 93 commits, I authored **20 commits**: initial relational `Schema.sql` & `PersonsDirectory` UI (`2bdd78c`, `4720e61`); `UserManagement`, `AuditLogs`, `Support`, and all 5 `Settings` UI pages (`c86a720`–`34e6eda`); and the Dec 2 `NetraDB` database integration for `PersonsDirectory`/`PersonProfile`/`NetworkAnalysis` (`f9dd4bd`), `Default`/`Analytics`/`RiskAnalysis` (`3de122c`), and the 5-page `Settings` persistence suite (`c1354bf`).

**Q80. Which parts did your teammates Meet Kotecha and Digvijay Vaghela build?**  
Digvijay built the 6-repo Dapper DAL (`0efa287`), `Security/` layer (`59133d1`), `RegisterCase`/`CrimeCases`/`CrimeMap` DB wiring (`3181a75`), and `UserManagement`/`AuditLogs` DB wiring (`4dcb243`). Meet created `NetraDB_Schema.sql` (`2219525`), led the core Dashboard/Map UI, built `AIAssistantHandler`/`GlobalSearchHandler` (`ffe1eb8`), wired `InvestigationWorkspace`/`ImageInvestigation`/`BulkDataImport` (`066cec8`), and `Alerts`/`Reports`/`Support` (`c4a7722`).

---

## Section 5: Practical Source-Code Demonstrations (Q81–Q100)

**Q81. What happens step-by-step when you click the Login button?**  
`btnSignIn` triggers `Login.btnSignIn_Click` (`Login.aspx.cs` L19) → checks `Page.IsValid` → queries `UserRepository.GetByEmailOrName` → verifies `IsActive` and `PasswordHasher.VerifyPassword` → creates `UserSessions` row → sets `Session` variables → logs `USER_LOGIN` → redirects to `Default.aspx`.

**Q82. Show me how your Global Search bar works from typing to showing results.**  
Typing in `#txtGlobalSearch` (`Site.Master` L315) runs `netraGlobalSearch()` (L343), debounces 200 ms, calls `fetch('GlobalSearchHandler.ashx?q=...')` (L351), hits `GlobalSearchHandler.ProcessRequest` (L12) which verifies `Session["UserId"]`, queries `CaseRepository.GetCases` & `PersonRepository.GetPersons` (top 6 each), returns JSON, and JS escapes results via `escapeHtml()` (L381) into `#globalSearchDropdown`.

**Q83. How does Dashboard (`Default.aspx`) populate its KPIs and 3 charts?**  
`Default.Page_Load` calls `GetDashboardKpis()`, `GetMonthlyCaseSeries(6)`, `GetCasesByCategory()`, and `GetCasesByDistrict()`, serializes JSON strings with `Newtonsoft.Json`, and Chart.js `4.4.3` reads `<%= TrendLabelsJson %>` etc. to draw Line, Doughnut, and Bar charts.

**Q84. What happens when a High or Critical case is submitted in `RegisterCase.aspx`?**  
`PersistCase` (`RegisterCase.aspx.cs` L143–150) detects `model.Severity == "Critical" || model.Severity == "High"` and automatically calls `alertRepo.CreateAlert(...)` into `dbo.Alerts` in addition to saving the case, notes, evidence, and linked persons.

**Q85. How does `CrimeCases.aspx` open a case drawer and add notes?**  
Clicking Inspect triggers `rptCases_ItemCommand` (`CrimeCases.aspx.cs` L92) → `LoadCaseDetail(caseId)` stores `CaseID` in `hfSelectedCaseId` and binds `GetCaseNotes`. Clicking `+ Add Note` reads `hfSelectedCaseId.Value` and inserts into `CaseNotes`.

**Q86. Why does `InvestigationWorkspace.aspx` use `AutoPostBack="true"` on `ddlSelectCase`?**  
Changing the selected case triggers `ddlSelectCase_SelectedIndexChanged` (`InvestigationWorkspace.aspx.cs` L59), forcing `LoadWorkspace(forceSummaryRefresh: true)` to reload that case's summary, status, Leaflet pin, notes, and persons.

**Q87. How does `CrimeMap.aspx` handle cases that were saved without Latitude/Longitude?**  
`CrimeMap.aspx.cs` (L21–24) computes a deterministic grid offset around `[12.9716, 77.5946]` so every case still appears on the Leaflet map without overlapping blindly.

**Q88. Explain the Risk Score formula in `RiskAnalysis.aspx.cs`.**  
Line 41: `Math.Min(100, 25 + crit * 25 + high * 15 + total * 5)`—base 25 points, +25 per Critical case, +15 per High case, +5 per total case, capped at 100.

**Q89. How does `NetworkAnalysis.aspx` draw its SVG graph?**  
`BuildGraph()` (`NetworkAnalysis.aspx.cs` L60–128) serializes person nodes (`P_<id>`), linked case nodes (`C_<id>`), and edges from `PersonRelationships` & `CasePersons` into `GraphJson`; JS `renderNetworkSvg()` (`NetworkAnalysis.aspx` L123–155) outputs SVG `<line>`, `<circle>`, and `<rect>` elements.

**Q90. How does `ImageInvestigation.aspx.cs` extract GPS coordinates from a photo?**  
`ReadGpsCoordinate` (L131–145) reads EXIF tags `0x0002` (Lat) and `0x0004` (Lng), parses 24-byte DMS rationals (`degrees + minutes/60 + seconds/3600`), and negates the coordinate if hemisphere tag (`0x0001`/`0x0003`) is `'S'` or `'W'`.

**Q91. What happens if I upload a `.txt` or `.exe` file to `ImageInvestigation.aspx`?**  
Line 40–45 checks `AllowedExtensions` (`.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`) and immediately aborts with an error message without saving or hashing the file.

**Q92. How does `BulkDataImport.aspx.cs` parse CSV rows containing commas inside quotes?**  
`ParseCsvLine` (`L171–195`) toggles `bool inQuotes` on `"` characters so commas inside quoted titles (`"Theft, Downtown"`) stay inside one column.

**Q93. How does `Reports.aspx.cs` generate both a table preview and a downloadable CSV?**  
`BuildReportTable()` (L22–83) returns an ADO.NET `DataTable` from the selected repository; `btnPreview` binds it to `gvReport`, while `btnDownloadCsv` formats quoted CSV rows with `Response.ContentType = "text/csv"`.

**Q94. How does `PersonsDirectory.aspx` open a full profile for a suspect?**  
Clicking a person links to `PersonProfile.aspx?id=<PersonID>`; `PersonProfile.Page_Load` reads `Request.QueryString["id"]`, stores it in `hfPersonId`, and loads linked cases and relationships.

**Q95. How do `PersonProfile.aspx` and `NetworkAnalysis.aspx` avoid duplicate `CasePersons` links?**  
`PersonRepository.LinkPersonToCase` (L104) uses `IF NOT EXISTS (SELECT 1 FROM dbo.CasePersons WHERE CaseID = @CaseID AND PersonID = @PersonID)` before inserting.

**Q96. Demonstrate how `AuditLogs.aspx` navigates between Page 1 and Page 2.**  
`hfPage` stores the active page; clicking `btnNext` (`AuditLogs.aspx.cs` L85) increments page and calls `BindLogs(p + 1)` which executes SQL `OFFSET 25 ROWS FETCH NEXT 25 ROWS ONLY`.

**Q97. What happens when an admin creates a user in `UserManagement.aspx`?**  
`btnSaveUser_Click` (L86–106) requires a 6+ char password, hashes it with `PasswordHasher.HashPassword`, inserts into `Users` plus default rows into `UserPreferences` & `NotificationPreferences`, and logs `USER_CREATED`.

**Q98. What happens when you change your password in `SecuritySettings.aspx`?**  
`btnChangePassword_Click` (`SecuritySettings.aspx.cs` L35–65) checks length >= 6 and confirmation match, verifies `txtCurrentPassword` via `PasswordHasher.VerifyPassword`, hashes the new password with PBKDF2-SHA256, updates `Users`, and logs `PASSWORD_CHANGED`.

**Q99. How does `AppearanceSettings.aspx` dynamically preview the saved accent color?**  
`AppearanceSettings.aspx.cs` (L40) saves `AccentColor` to `UserPreferences` and sets `ActiveAccentHex`; the script at `AppearanceSettings.aspx` (L68–69) updates CSS variable `--netra-accent`.

**Q100. Why does clicking Logout (`btnLogout`) in `Settings.aspx` work even if Profile text boxes are invalid?**  
Because `btnLogout` has `CausesValidation="false"` (`Settings.aspx` L32) while `btnSaveChanges` uses `ValidationGroup="SettingsGroup"` (L66). `btnLogout_Click` revokes `UserSessions`, logs `USER_LOGOUT`, clears/abandons `Session`, and redirects to `Login.aspx`.
