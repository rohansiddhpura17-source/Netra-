# NETRA — 55+ Project-Specific Viva & Interview Questions

Every answer below is grounded directly in the verified NETRA Web Forms source code and `NetraDB_Schema.sql`.

---

## Section A: Project Overview & Architecture (Q1–Q10)

**Q1. What is NETRA and why is it called a Decision-Support System?**  
NETRA (*Neural Threat Intelligence & Response Analytics*) centralizes crime cases, persons of interest, relationship graphs, maps, and forensic metadata to assist investigators. It never makes automated arrests, charges, or guilt determinations—the human analyst always makes final decisions.

**Q2. What architecture pattern does NETRA follow?**  
A 3-layer N-Tier Web Forms architecture inside `Netra.csproj`: Presentation (`*.aspx`, `Site.Master`, `*.ashx`), Security & Cross-Cutting (`Netra.Security` in `Security/`), and Data Access Layer (`Netra.DAL` in `DAL/Models` + `DAL/Repositories` + `DbConnectionFactory`).

**Q3. Why did the team choose ASP.NET Web Forms (.NET Framework 4.8.1) and Dapper instead of Entity Framework?**  
Web Forms gives rapid stateful server controls (`Repeater`, `GridView`, `RequiredFieldValidator`, `FileUpload`) with Master Pages, while Dapper (`2.1.35`) gives near-ADO.NET raw speed and direct T-SQL control (`JOIN`, `OFFSET/FETCH`, `SCOPE_IDENTITY()`) without heavy EF change-tracking overhead.

**Q4. How is `Global.asax.cs` used on startup?**  
`Application_Start` (`Global.asax.cs` L14–19) registers FriendlyUrls via `RouteConfig.RegisterRoutes(RouteTable.Routes)` and script bundles (`WebFormsJs`, `MsAjaxJs`, `modernizr`, jQuery) via `BundleConfig.RegisterBundles(BundleTable.Bundles)`.

**Q5. How do pages share a common sidebar and top header without duplicating HTML?**  
Pages set `MasterPageFile="~/Site.Master"` and inject content into `<asp:ContentPlaceHolder ID="MainContent">` (`Site.Master` L335). `Site.Master.cs` (`SetActiveMenu`, L28–113) inspects `Request.Url.AbsolutePath` to highlight the active nav item dynamically and binds `UnreadAlertCount` (`L16–17`).

**Q6. Why are `.ashx` HTTP handlers used alongside `.aspx` pages?**  
`.ashx` (`IHttpHandler`) skips the entire Web Forms control tree and ViewState lifecycle, making JSON AJAX endpoints (`GlobalSearchHandler.ashx.cs`, `AIAssistantHandler.ashx.cs`) fast and lightweight.

**Q7. Why do `GlobalSearchHandler` and `AIAssistantHandler` implement `IReadOnlySessionState`?**  
By default, `.ashx` handlers cannot read `context.Session`. Implementing `IReadOnlySessionState` gives access to `Session["UserId"]` for authentication checks (returning HTTP `401` if unauthenticated) without placing an exclusive session write lock across concurrent AJAX calls.

**Q8. Why is `DbConnectionFactory` implemented as a `static` class?**  
Opening a `SqlConnection` from `ConfigurationManager.ConnectionStrings["NetraDB"]` is stateless; a static factory (`DAL/DbConnectionFactory.cs` L7–21) avoids redundant object allocations and standardizes missing-config error handling.

**Q9. Does NETRA use a Dependency Injection (DI) container?**  
No. Standard .NET Framework 4.8.1 Web Forms instantiates pages with parameterless constructors, so repositories are instantiated directly (`new CaseRepository()`). Adding `WebObjectActivator` + repository interfaces is a planned improvement.

**Q10. How does `RouteConfig.cs` work?**  
`RouteConfig.RegisterRoutes` (`App_Start/RouteConfig.cs` L11–16) calls `routes.EnableFriendlyUrls(settings)` with `RedirectMode.Permanent`, allowing clean URLs like `/CrimeCases` alongside `.aspx`.

---

## Section B: Security, Authentication & RBAC (Q11–Q22)

**Q11. How does NETRA protect every page against unauthenticated access?**  
All 22 protected pages inherit `Netra.Security.BaseAuthenticatedPage` instead of `System.Web.UI.Page`. `BaseAuthenticatedPage.OnInit` (`Security/BaseAuthenticatedPage.cs` L22–40) runs before `Page_Load`, checks `Session["UserId"]` / `Session["SessionId"]`, and calls `UserRepository.ValidateAndTouchSession`.

**Q12. Why did you override `OnInit` instead of checking Session inside `Page_Load`?**  
In the ASP.NET Page Lifecycle, `Init` executes *before* `Load` and button click events. Blocking unauthenticated users in `OnInit` guarantees no child `Page_Load` database query or event handler can ever run for an unauthorized request.

**Q13. Why track sessions in SQL Server (`UserSessions`) in addition to ASP.NET `Session`?**  
Database session rows enable remote session inspection (`SecuritySettings.aspx`), "Revoke All Other Sessions" (`btnRevokeOthers_Click`), and instant forced sign-out when an administrator deactivates a user (`UserRepository.SetUserActiveStatus` L128–131).

**Q14. Explain how `PasswordHasher.HashPassword` works.**  
In `Security/PasswordHasher.cs` (L14–32), it generates a 16-byte cryptographic random salt via `RandomNumberGenerator.Create()`, derives a 32-byte subkey using `Rfc2898DeriveBytes` (PBKDF2-HMAC-SHA256) with `100,000` iterations, and stores `"PBKDF2$SHA256$100000$<saltB64>$<subkeyB64>"`.

**Q15. What happens if an older user still has an unsalted SHA-256 hash in the database?**  
`PasswordHasher.VerifyPassword` (`Security/PasswordHasher.cs` L73–92) recognizes 64-character hex strings, verifies the SHA-256 digest, and sets `out bool needsUpgrade = true`. `Login.aspx.cs` (L43–48) then immediately re-hashes the password with PBKDF2-SHA256, updates `Users.PasswordHash`, and writes `PASSWORD_HASH_UPGRADED` to `AuditLogs`.

**Q16. What is `FixedTimeEquals` and why is it in `PasswordHasher.cs`?**  
Lines 97–108 compare two byte arrays using bitwise OR (`diff |= a[i] ^ b[i]`) across the full array instead of stopping on the first mismatched byte, preventing timing side-channel attacks.

**Q17. How is Role-Based Access Control (RBAC) implemented?**  
Each user has a `RoleID` FK to `Roles`. On login, `Session["Role"]` is populated. Restricted pages such as `UserManagement.aspx.cs` (L16) call `RequireRole("Administrator", "Admin")` (`BaseAuthenticatedPage.cs` L42–55), which logs `UNAUTHORIZED_ACCESS` and redirects unauthorized users to `Default.aspx?error=forbidden`.

**Q18. How is administrator self-lockout prevented?**  
In `UserManagement.aspx.cs` (L124–129), toggling active status checks `if (targetUserId == CurrentUserId && currentlyActive)` and aborts with a warning banner so the sole admin cannot lock themselves out.

**Q19. How does Password Recovery (`ForgotPassword.aspx.cs`) generate and verify reset tokens?**  
`btnReset_Click` (L44–53) generates 18 CSPRNG bytes formatted as a 36-char uppercase hex token with a 30-minute UTC expiry (`DateTime.UtcNow.AddMinutes(30)`). `GetByResetToken` (`UserRepository.cs` L179–193) validates `Email`, `ResetToken`, and `ResetTokenExpiry > GETUTCDATE()`, and `UpdatePasswordHash` clears `ResetToken = NULL` after use.

**Q20. How does NETRA prevent SQL Injection?**  
Every repository method uses Dapper parameterized SQL (`@Search`, `@Email`, `@UserID`, `@Severity`), never concatenating raw user input into SQL strings.

**Q21. How does NETRA mitigate XSS and cookie theft?**  
`Web.config` L24 sets `<httpCookies httpOnlyCookies="true" />`. Markup uses ASP.NET HTML-encoding expressions `<%: ... %>`, client templates call `escapeHtml()` (`Site.Master` L381, `NetworkAnalysis.aspx` L170, `CrimeMap.aspx`), and `AIAssistant.aspx` uses `.textContent` (L67, L83) instead of `innerHTML`.

**Q22. How is the client IP address captured in `AuditService.cs`?**  
`AuditService.GetClientIp` (L22–32) inspects `HTTP_X_FORWARDED_FOR` (splitting on `,` to take the original IP), falls back to `request.UserHostAddress`, and normalizes `"::1"` to `"127.0.0.1"`.

---

## Section C: Database Schema, SQL & Dapper (Q23–Q35)

**Q23. How many tables are in `NetraDB` and how are they organized?**  
14 tables in `NetraDB_Schema.sql`: Authentication (`Roles`, `Users`, `UserSessions`), Cases (`CaseStatuses`, `CrimeCases`, `CaseNotes`), Persons & Graph (`Persons`, `CasePersons`, `PersonRelationships`), Alerts & Settings (`Alerts`, `NotificationPreferences`, `UserPreferences`), Operations (`BulkDataImports`, `AuditLogs`).

**Q24. How is a many-to-many relationship between Cases and Persons modeled?**  
Through the `CasePersons` junction table (`NetraDB_Schema.sql` L123–129) containing `CaseID` FK, `PersonID` FK, and `RoleInCase` (`Suspect`, `Victim`). `PersonRepository.LinkPersonToCase` (L104) uses `IF NOT EXISTS` to prevent duplicate links.

**Q25. How does `PersonRelationships` model the suspect network?**  
It is a self-referencing bridge table linking `Person1ID` and `Person2ID` back to `Persons(PersonID)`, storing `RelationshipType` and `StrengthScore DECIMAL(3,2)`.

**Q26. How is a 1-to-1 relationship enforced on `UserPreferences`?**  
`UserID INT NOT NULL FOREIGN KEY REFERENCES [Users](UserID) UNIQUE` (`NetraDB_Schema.sql` L174), combined with `IF NOT EXISTS` auto-creation in `SettingsRepository.GetUserPreferences` (L68–74).

**Q27. Why does `CrimeCases` use `DECIMAL(9,6)` for `Latitude` and `Longitude`?**  
Fixed-point `DECIMAL(9,6)` provides sub-meter geospatial precision without binary floating-point rounding drift (`float`/`double`), ideal for Leaflet map pins.

**Q28. How does `CaseRepository.GetCases` support optional filters in a single query?**  
Lines 27–33 use `WHERE (@Search IS NULL OR ...) AND (@CrimeType IS NULL OR ...) ...`, converting `"All"` UI selections into C# `null` (L43–46) so SQL evaluates disabled predicates cleanly.

**Q29. How does `CaseRepository.GetDashboardKpis()` minimize database round-trips?**  
Lines 197–218 run all 6 `COUNT(*)` scalar subqueries (`TotalCases`, `OpenCases`, `ClosedCases`, `HighSeverityCases`, `ActiveAlerts`, `TotalPersons`) inside one `SELECT` statement mapped via `conn.QueryFirst<dynamic>(sql)`.

**Q30. How does `CaseRepository.GetMonthlyCaseSeries` avoid gaps in chart months?**  
SQL groups existing cases by `FORMAT(IncidentDate, 'yyyy-MM')`, then C# loops over the last `months` (6 by default, lines 284–290) and inserts `0` for any month missing from the query dictionary.

**Q31. How does `AuditLogs` pagination work?**  
`AuditRepository.GetLogs` (L30–72) runs a filtered `COUNT(*)` plus `OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY` (`PageSize = 25` in `AuditLogs.aspx.cs` L11) so only 25 rows cross the wire per page.

**Q32. Why does `AuditLogs.UserID` allow `NULL`?**  
Failed login attempts for non-existent emails or unknown password-reset requests have no valid `UserID` (`AuditService.Log(null, ...)` in `ForgotPassword.aspx.cs` L38). Queries use `LEFT JOIN dbo.Users` + `COALESCE(u.FullName, 'System')`.

**Q33. Why do `CreateCase` and `CreatePerson` accept optional `existingConn` and `tx` parameters?**  
To participate in an external ADO.NET transaction during `BulkDataImport` (`BulkDataImport.aspx.cs` L60–140) while still opening/closing their own connection when called standalone from `RegisterCase` or `PersonsDirectory`.

**Q34. Why does `CreateCase` end with `SELECT CAST(SCOPE_IDENTITY() AS INT);`?**  
To retrieve the newly generated identity `CaseID` safely within the current scope/session (unlike `@@IDENTITY`, which can be affected by triggers) so `RegisterCase` can immediately attach `CaseNotes`, `CasePersons`, and `Alerts`.

**Q35. How does `SettingsRepository.SaveNotificationPreferences` avoid duplicate rows?**  
Lines 33–52 execute an atomic T-SQL `IF EXISTS (SELECT 1 ... WHERE UserID = @UserID) UPDATE ... ELSE INSERT ...` upsert.

---

## Section D: Operational Modules, Forensics, GIS & AI (Q36–Q55)

**Q36. Walk through everything `RegisterCase.aspx.cs` does when clicking "Register Case".**  
1) Checks `Page.IsValid`; 2) Parses date/time and invariant decimal coordinates; 3) Guards against duplicate `CaseNumber` with UUID fallback; 4) Inserts into `CrimeCases`; 5) Logs initial `CaseNote` and saves uploaded evidence to `~/App_Data/Uploads`; 6) Links or auto-creates Suspect and Victim in `Persons` + `CasePersons`; 7) Auto-creates an `Alerts` row if severity is `High` or `Critical`; 8) Writes `CASE_CREATED` to `AuditLogs`.

**Q37. How does `CrimeMap.aspx` plot incidents that lack latitude/longitude?**  
`CrimeMap.aspx.cs` (L21–24, L36–37) checks `c.Latitude.HasValue`; if null, it computes a deterministic grid offset around Bengaluru (`12.9716`, `77.5946`) so every case remains visible without stacking identically on one pixel.

**Q38. How does `RiskAnalysis.aspx.cs` calculate district risk scores?**  
Lines 35–55 group cases by `District` and compute `score = Math.Min(100, 25 + crit * 25 + high * 15 + total * 5)`. Scores `>= 80` classify as `CRITICAL`, `>= 55` as `ELEVATED`, and below `55` as `MODERATE`.

**Q39. How does `NetworkAnalysis.aspx` build and render the link graph?**  
`NetworkAnalysis.aspx.cs` (`BuildGraph`, L60–128) maps `Persons` (`P_<id>`) and linked `CrimeCases` (`C_<id>`) into `nodes`, and `PersonRelationships` + `CasePersons` into `edges`, serialized as `GraphJson`. Client JS computes coordinates and draws SVG `<line>`, `<circle>` (persons), and `<rect>` (cases) elements with click inspection.

**Q40. How does `ImageInvestigation.aspx.cs` extract EXIF metadata and GPS?**  
Using `System.Drawing.Image.FromStream` (`L67`), it inspects `PropertyIdList` for Camera Make (`0x010F`), Model (`0x0110`), DateTimeOriginal (`0x9003`), and GPS Latitude/Longitude (`0x0002`, `0x0004` + hemisphere refs `0x0001`, `0x0003`), converting 24-byte rational DMS triplets (`degrees + minutes/60 + seconds/3600`) to signed decimal degrees.

**Q41. How is uploaded file security handled in `ImageInvestigation` and `BulkDataImport`?**  
Both enforce extension allowlists (`AllowedExtensions` for images, `.csv` for import), store files outside public root in `~/App_Data/Uploads` (`App_Data` is blocked from direct HTTP download by IIS), and sanitize names using `Path.GetFileName(...)` to block `../` path traversal.

**Q42. How does `ImageInvestigation.aspx.cs` verify file integrity?**  
Lines 49–52 hash raw `fileBytes` using `SHA256.Create()` and optionally append the full 64-character SHA-256 hex digest to `CaseNotes` (`L115`) for chain-of-custody verification.

**Q43. Explain the custom CSV parser in `BulkDataImport.aspx.cs`.**  
Simple `line.Split(',')` breaks when titles/notes contain commas inside quotes. `ParseCsvLine` (`L171–195`) tracks a `bool inQuotes` state machine so commas inside `"..."` remain part of a single column.

**Q44. What happens in `BulkDataImport.aspx.cs` when row 4 of a 10-row CSV fails vs. when SQL disconnects?**  
A malformed row is caught inside the inner `try/catch` (`L74–125`) and increments `failed` without aborting the loop (`status = "Completed with Warnings"`). If an outer fatal DB exception occurs, `tx.Rollback()` (`L134`) rolls back the transaction (`status = "Rolled Back"`).

**Q45. How does CSV export in `Reports.aspx.cs` and `RiskAnalysis.aspx.cs` handle embedded quotes?**  
Strings are wrapped in quotes and internal quotes are doubled (`val.Replace("\"", "\"\"")` in `Reports.aspx.cs` L110; `CsvEscape` in `AuditLogs.aspx.cs` L112) in accordance with RFC 4180 CSV escaping.

**Q46. How does `AIAssistantHandler.ashx.cs` work offline without an OpenAI API key?**  
If `ConfigurationManager.AppSettings["AIAssistantApiKey"]` is empty (or the HTTP call fails), `BuildFallbackBriefing` (`L120–160`) formats a live briefing directly from `CaseRepository`, `PersonRepository`, and `AlertRepository` KPIs and search matches.

**Q47. Why is `HttpClient` declared `private static readonly SharedHttp` in `AIAssistantHandler.ashx.cs`?**  
Creating and disposing a new `HttpClient` per request exhausts OS TCP sockets (`TIME_WAIT` socket exhaustion). Sharing a single static instance (`L19`) with a 25-second timeout avoids port exhaustion.

**Q48. How does global top-bar search work (`Site.Master` + `GlobalSearchHandler.ashx`)?**  
Typing triggers `netraGlobalSearch` (`Site.Master` L343–380) with a `200ms` debounce timer (`setTimeout`), sending `fetch('GlobalSearchHandler.ashx?q=...')`. The handler returns top 6 matching cases and top 6 matching persons as JSON, and JS safely renders links using `escapeHtml()`.

**Q49. How are `ValidationGroup` attributes used in `Settings.aspx` and `ForgotPassword.aspx`?**  
When a page has two unrelated buttons (e.g., `Request Token` vs. `Confirm Reset` in `ForgotPassword.aspx` L240/L245, or `Save Profile` vs. `Logout` in `Settings.aspx`), assigning `ValidationGroup` ensures clicking Logout or Confirm Reset does not get blocked by unrelated validators (`CausesValidation="false"`).

**Q50. How does `AppearanceSettings.aspx.cs` apply the user's chosen accent color?**  
`AppearanceSettings.aspx.cs` (L15, L40) loads `UserPreferences.AccentColor` into `ActiveAccentHex`, and `AppearanceSettings.aspx` (L67–70) updates CSS custom property `--netra-accent` via `document.documentElement.style.setProperty('--netra-accent', accent)`.

**Q51. Why does `NetraDB_Schema.sql` use `DROP TABLE` statements in a specific order (lines 20–33)?**  
Child tables with foreign keys (`UserSessions`, `CaseNotes`, `CasePersons`, etc.) must be dropped *before* parent tables (`CrimeCases`, `Persons`, `Users`, `Roles`), otherwise SQL Server throws foreign-key constraint violation errors.

**Q52. Why does `PersonProfile.aspx.cs` store `PersonID` in a HiddenField (`hfPersonId`)?**  
Query strings (`?id=2`) are still accessible on postback, but persisting `hfPersonId.Value` inside Web Forms ViewState (`PersonProfile.aspx.cs` L11, L32) guarantees `btnLinkCase_Click` and `btnAddAssociate_Click` retain the active person ID consistently across PostBacks.

**Q53. Why does `Login.aspx.cs` call `Response.Redirect("~/Default.aspx", false); Context.ApplicationInstance.CompleteRequest();` instead of `Response.Redirect(url, true)`?**  
Passing `true` calls `Thread.Abort()`, throwing a `ThreadAbortException` internally. Passing `false` + `CompleteRequest()` cleanly skips remaining lifecycle events without thread-abort overhead.

**Q54. How does `Site.Master` highlight multiple related routes under one sidebar item?**  
In `Site.Master.cs` (`SetActiveMenu`, L53, L69, L109), sub-pages map to their parent section—e.g., `/registercase` activates `navCrimeCases`, `/personprofile` activates `navPersons`, and `/securitysettings`, `/notificationsettings`, `/appearancesettings`, `/systempreferences` all activate `navSettings`.

**Q55. Why did `NetraDB_Schema.sql` and `.csproj` fail to build natively on macOS?**  
`Netra.csproj` targets `.NET Framework 4.8.1` (`TargetFrameworkVersion=v4.8.1`) and imports `Microsoft.WebApplication.targets` from Windows Visual Studio. macOS `.NET` SDK and Mono lack `.NET 4.8.1` Web Forms targeting packs—so full compilation and IIS Express execution require Windows Visual Studio + LocalDB.
