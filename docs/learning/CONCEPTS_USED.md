# NETRA — Software Engineering & Technical Concepts Implemented

This document maps every programming, OOP, architecture, database, security, validation, and integration concept **actually implemented** in the NETRA repository (`Netra.csproj`), along with honest notes on concepts that are intentionally absent or deferred in the current codebase.

For every implemented concept, all eight revision/interview checkpoints are provided.

---

## 1. OOP Concept — Inheritance & Template Method Hook (`BaseAuthenticatedPage`)

1. **What is it?** Inheritance allows a child class to reuse and extend fields, properties, and methods from a parent class. Overriding `OnInit` acts like a Template Method hook in the ASP.NET Page lifecycle.
2. **Why is it used?** Instead of duplicating session and role checks across 20+ Web Forms pages, authentication lives in one reusable base class.
3. **Where is it used in NETRA?** `BaseAuthenticatedPage` inherits `System.Web.UI.Page`, and every protected page (`Default`, `CrimeCases`, `UserManagement`, etc.) inherits `BaseAuthenticatedPage`.
4. **File & Line Number:** `Security/BaseAuthenticatedPage.cs` (lines 8–40), e.g. `UserManagement.aspx.cs` (line 10).
5. **Actual Code Example (`Security/BaseAuthenticatedPage.cs`, L8–39):**
```csharp
public class BaseAuthenticatedPage : Page
{
    protected int CurrentUserId => Session["UserId"] is int id ? id : (int.TryParse(Convert.ToString(Session["UserId"]), out int parsed) ? parsed : 0);

    protected override void OnInit(EventArgs e)
    {
        if (Session == null || Session["UserId"] == null || CurrentUserId <= 0 || CurrentSessionId <= 0)
        {
            RedirectToLogin();
            return;
        }

        var userRepo = new UserRepository();
        if (!userRepo.ValidateAndTouchSession(CurrentSessionId, CurrentUserId))
        {
            Session.Clear();
            Session.Abandon();
            RedirectToLogin();
            return;
        }

        base.OnInit(e);
    }
}
```
6. **Beginner-Friendly Explanation:** Before any protected page loads its data (`Page_Load`), ASP.NET automatically runs `OnInit`. Because `BaseAuthenticatedPage` intercepts `OnInit`, unauthenticated or revoked users are kicked back to `Login.aspx` immediately.
7. **What would happen without it?** Developers would have to copy-paste `if (Session["UserId"] == null)` into 22 separate pages, creating security holes whenever one page is forgotten.
8. **How to explain in an interview:** *"In NETRA, I leveraged OOP inheritance by creating a `BaseAuthenticatedPage` extending `System.Web.UI.Page` and overriding `OnInit` so every protected page automatically validates the SQL-backed session before `Page_Load` executes."*

---

## 2. OOP Concept — Encapsulation & Partial Classes (Web Forms Code-Behind)

1. **What is it?** Encapsulation hides internal state (`private set`, `private` helper methods) while exposing only controlled properties/events. `partial class` splits one C# class across `.aspx.cs` (logic) and `.aspx.designer.cs` (control declarations).
2. **Why is it used?** Separates auto-generated UI control fields from developer logic and prevents `.aspx` markup from mutating server properties.
3. **Where is it used in NETRA?** Every `.aspx` page and `Site.Master` (`Default.aspx.cs`, `Analytics.aspx.cs`, `CrimeCases.aspx.cs`).
4. **File & Line Number:** `Default.aspx.cs` (lines 9–24) and `CrimeCases.aspx.cs` (lines 8, 60–75, 100–118).
5. **Actual Code Example (`Default.aspx.cs`, L9–16):**
```csharp
public partial class Default : BaseAuthenticatedPage
{
    public int TotalCases { get; private set; }
    public int OpenCases { get; private set; }
    public int ClosedCases { get; private set; }
```
6. **Beginner-Friendly Explanation:** `TotalCases` can be read inside `Default.aspx` using `<%: TotalCases %>`, but `private set` guarantees only `Default.aspx.cs` can assign it. Meanwhile, `partial` lets Visual Studio manage `rptDistricts` inside `Default.aspx.designer.cs` without cluttering our logic file.
7. **What would happen without it?** Designer declarations would mix with business logic, and page state could be corrupted from outside code.
8. **How to explain in an interview:** *"ASP.NET Web Forms uses C# partial classes to split designer control bindings from event logic, and we used `private set` properties to expose read-only KPIs and JSON payloads to the markup."*

---

## 3. Design Pattern — Repository Pattern + Connection Factory

1. **What is it?** The Repository Pattern abstracts SQL queries behind domain-focused classes (`CaseRepository`, `PersonRepository`). A Factory method (`DbConnectionFactory.CreateOpenConnection()`) centralizes object creation.
2. **Why is it used?** Keeps raw SQL out of UI `.aspx.cs` files, avoids repeating connection string reading, and centralizes query logic.
3. **Where is it used in NETRA?** `DAL/DbConnectionFactory.cs` and all 6 classes in `DAL/Repositories/`.
4. **File & Line Number:** `DAL/DbConnectionFactory.cs` (lines 7–21) and `DAL/Repositories/CaseRepository.cs` (lines 10–51).
5. **Actual Code Example (`DAL/DbConnectionFactory.cs`, L7–21):**
```csharp
public static class DbConnectionFactory
{
    public static SqlConnection CreateOpenConnection()
    {
        var connSetting = ConfigurationManager.ConnectionStrings["NetraDB"];
        if (connSetting == null || string.IsNullOrWhiteSpace(connSetting.ConnectionString))
        {
            throw new InvalidOperationException("Connection string 'NetraDB' is not configured in Web.config.");
        }

        var connection = new SqlConnection(connSetting.ConnectionString);
        connection.Open();
        return connection;
    }
}
```
6. **Beginner-Friendly Explanation:** Instead of writing `new SqlConnection(...)` and `SELECT * FROM CrimeCases` inside every button click handler, pages simply call `new CaseRepository().GetCases(...)`.
7. **What would happen without it?** SQL strings and connection logic would be duplicated across dozens of `.aspx.cs` files; changing one column name would break half the application.
8. **How to explain in an interview:** *"We organized data access using a Repository layer paired with a static `DbConnectionFactory`. Every page calls strongly-typed repository methods powered by Dapper instead of embedding SQL inside UI code-behinds."*

---

## 4. Database & DBMS — Micro-ORM Mapping (`Dapper`) & Relational Normalization

1. **What is it?** Dapper maps SQL result sets directly into C# POCO classes (`DAL/Models/*.cs`) using parameterized ADO.NET commands. Normalization splits repeating attributes and many-to-many links into separate tables with Foreign Keys (`Roles`, `CaseStatuses`, `CasePersons`).
2. **Why is it used?** Eliminates error-prone `SqlDataReader["ColumnName"]` boilerplate while keeping full control over T-SQL performance.
3. **Where is it used in NETRA?** `NetraDB_Schema.sql` (14 tables) and all `DAL/Repositories/*.cs`.
4. **File & Line Number:** `DAL/Repositories/CaseRepository.cs` (lines 20–51), `NetraDB_Schema.sql` (lines 74–140).
5. **Actual Code Example (`DAL/Repositories/CaseRepository.cs`, L22–39):**
```csharp
const string sql = @"
    SELECT c.*, s.StatusName, u.FullName AS AssignedOfficerName
    FROM dbo.CrimeCases c
    INNER JOIN dbo.CaseStatuses s ON c.StatusID = s.StatusID
    LEFT JOIN dbo.Users u ON c.AssignedOfficerID = u.UserID
    WHERE (@Search IS NULL OR c.CaseNumber LIKE @SearchLike ...)
    ORDER BY c.IncidentDate DESC, c.CaseID DESC";
...
return conn.Query<CrimeCase>(sql, new { Search = normSearch, ... }).ToList();
```
6. **Beginner-Friendly Explanation:** Dapper runs the `JOIN` query and automatically fills each `CrimeCase` C# object's `CaseID`, `Title`, `StatusName`, and `AssignedOfficerName` properties by matching column names.
7. **What would happen without it?** We would write hundreds of lines of manual `reader.GetInt32(0)` casting code or duplicate status/user names in every case row (causing update anomalies).
8. **How to explain in an interview:** *"We paired normalized SQL Server tables—including `CaseStatuses` lookup and the `CasePersons` junction table—with Dapper micro-ORM to map joined T-SQL results cleanly into C# models."*

---

## 5. DBMS — ACID Transactions (`BeginTransaction`, `Commit`, `Rollback`)

1. **What is it?** A database transaction groups multiple writes into an atomic unit (All-or-Nothing) using `SqlConnection.BeginTransaction()`.
2. **Why is it used?** During bulk CSV import, if an unexpected DB failure occurs mid-batch, partial/corrupted state must not remain committed.
3. **Where is it used in NETRA?** `BulkDataImport.aspx.cs`, `CaseRepository.CreateCase`, and `PersonRepository.CreatePerson` (optional `IDbConnection`/`IDbTransaction` overload parameters).
4. **File & Line Number:** `BulkDataImport.aspx.cs` (lines 60–140), `DAL/Repositories/CaseRepository.cs` (lines 83–117).
5. **Actual Code Example (`BulkDataImport.aspx.cs`, L60–62, 128–139):**
```csharp
using (var conn = DbConnectionFactory.CreateOpenConnection())
using (var tx = conn.BeginTransaction())
{
    try
    {
        ...
        caseRepo.CreateCase(new CrimeCase { ... }, conn, tx);
        ...
        tx.Commit();
    }
    catch (Exception ex)
    {
        tx.Rollback();
        status = "Rolled Back";
```
6. **Beginner-Friendly Explanation:** Think of a transaction like transferring money: either the whole batch succeeds (`Commit`) or an unexpected crash undoes the entire batch (`Rollback`). Individual malformed CSV rows are caught cleanly inside the loop and counted as `failed`.
7. **What would happen without it?** A crash or connection drop halfway through importing 500 CSV rows would leave partial records with no tracking integrity.
8. **How to explain in an interview:** *"Our bulk CSV importer opens a single `SqlConnection`, starts an ADO.NET transaction, and passes the `IDbTransaction` into Dapper repository methods so batch failures trigger `tx.Rollback()` cleanly."*

---

## 6. DBMS — Server-Side Pagination (`OFFSET / FETCH`) & Upserts

1. **What is it?** Querying only the current page of rows directly in SQL Server (`OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY`) and performing atomic check-and-insert/update (`IF EXISTS ... UPDATE ... ELSE INSERT`).
2. **Why is it used?** Fetching thousands of `AuditLogs` rows into C# memory slows down the browser and server; idempotent upserts prevent duplicate preference rows.
3. **Where is it used in NETRA?** `AuditRepository.GetLogs` and `SettingsRepository.SaveNotificationPreferences`.
4. **File & Line Number:** `DAL/Repositories/AuditRepository.cs` (lines 30–72), `DAL/Repositories/SettingsRepository.cs` (lines 30–58).
5. **Actual Code Example (`DAL/Repositories/AuditRepository.cs`, L44–50):**
```sql
SELECT l.*, COALESCE(u.FullName, 'System') AS UserName
FROM dbo.AuditLogs l
LEFT JOIN dbo.Users u ON l.UserID = u.UserID
...
ORDER BY l.Timestamp DESC, l.LogID DESC
OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY
```
6. **Beginner-Friendly Explanation:** On page 2 with `PageSize = 25`, SQL Server skips the first 25 rows (`@Offset = 25`) and returns only rows 26–50, while `COUNT(*)` computes total pages.
7. **What would happen without it?** Loading all audit logs with `SELECT *` would degrade memory and page load times as logs grow.
8. **How to explain in an interview:** *"Audit logs grow continuously, so we implemented SQL Server `OFFSET/FETCH` pagination with parameterized filters and an `out int totalCount` count query."*

---

## 7. Security & Cryptography — PBKDF2-SHA256 Password Hashing & Constant-Time Comparison

1. **What is it?** Key-stretching password hashing using `Rfc2898DeriveBytes` (PBKDF2 with HMAC-SHA256, 100,000 iterations, random 16-byte salt) paired with a constant-time byte comparison (`FixedTimeEquals`) and lazy migration from legacy SHA-256.
2. **Why is it used?** Plaintext or fast unsalted SHA-256 hashes can be cracked quickly using rainbow tables or GPUs; constant-time comparison mitigates timing side-channel attacks.
3. **Where is it used in NETRA?** `Security/PasswordHasher.cs`, called during login (`Login.aspx.cs`), password reset (`ForgotPassword.aspx.cs`), user creation (`UserManagement.aspx.cs`), and password change (`SecuritySettings.aspx.cs`).
4. **File & Line Number:** `Security/PasswordHasher.cs` (lines 14–108), `Login.aspx.cs` (lines 36–48).
5. **Actual Code Example (`Security/PasswordHasher.cs`, L19–31 & L97–108):**
```csharp
byte[] salt = new byte[SaltSize];
using (var rng = RandomNumberGenerator.Create())
{
    rng.GetBytes(salt);
}

byte[] subkey;
using (var pbkdf2 = new Rfc2898DeriveBytes(password, salt, Iterations, HashAlgorithmName.SHA256))
{
    subkey = pbkdf2.GetBytes(KeySize);
}

return $"{Prefix}{Iterations}${Convert.ToBase64String(salt)}${Convert.ToBase64String(subkey)}";
```
6. **Beginner-Friendly Explanation:** Each password gets a random 16-byte "salt" and is hashed 100,000 times. Even if two users choose the same password, their `PasswordHash` strings look completely different. On login, legacy SHA-256 users are automatically upgraded (`needsUpgrade = true`) without breaking their login.
7. **What would happen without it?** A SQL breach would expose passwords via rainbow tables, or two users with the same password would share identical hashes.
8. **How to explain in an interview:** *"We implemented PBKDF2-SHA256 with 100,000 iterations, CSPRNG 16-byte salts, XOR constant-time comparison, and transparent hash upgrading on login."*

---

## 8. Authentication, Session Tracking & RBAC

1. **What is it?** Server-side ASP.NET Session cookies verified against a database `UserSessions` table on every request, combined with Role-Based Access Control (`RequireRole`).
2. **Why is it used?** Storing authentication solely in an in-memory cookie means admins cannot remotely revoke a stolen session or immediately lock out a deactivated user.
3. **Where is it used in NETRA?** `Login.aspx.cs` (session creation), `Security/BaseAuthenticatedPage.cs` (validation + RBAC), `UserManagement.aspx.cs` (Admin-only gate), `SecuritySettings.aspx.cs` (session revocation).
4. **File & Line Number:** `Security/BaseAuthenticatedPage.cs` (lines 22–55), `UserManagement.aspx.cs` (line 16).
5. **Actual Code Example (`Security/BaseAuthenticatedPage.cs`, L42–55):**
```csharp
protected void RequireRole(params string[] allowedRoles)
{
    if (allowedRoles == null || allowedRoles.Length == 0) return;

    bool allowed = allowedRoles.Any(r =>
        CurrentUserRole.Equals(r, StringComparison.OrdinalIgnoreCase) ||
        (r.Equals("Admin", StringComparison.OrdinalIgnoreCase) && CurrentUserRole.Equals("Administrator", StringComparison.OrdinalIgnoreCase)));

    if (!allowed)
    {
        AuditService.Log(CurrentUserId, "UNAUTHORIZED_ACCESS", Page.GetType().BaseType?.Name ?? "Page", $"Access denied for role '{CurrentUserRole}'", Request);
        Response.Redirect("~/Default.aspx?error=forbidden", true);
    }
}
```
6. **Beginner-Friendly Explanation:** Every login creates a row in `UserSessions`. On every page visit, `ValidateAndTouchSession` checks that both the session AND the user account are still active. Admin pages call `RequireRole("Administrator", "Admin")` to block lower roles and log the attempt.
7. **What would happen without it?** A deactivated user or someone holding an old browser tab could still access sensitive data, and non-admin analysts could open `UserManagement.aspx`.
8. **How to explain in an interview:** *"We backed ASP.NET `Session` with a SQL Server `UserSessions` table so `BaseAuthenticatedPage.OnInit` validates every request against live database active flags and enforces RBAC via `RequireRole`."*

---

## 9. Web Security — HttpOnly Cookies, SQL Injection Prevention & XSS Encoding

1. **What is it?** Hardening cookies (`httpOnlyCookies="true"`), eliminating SQL string concatenation (Dapper `@Parameters`), and HTML-encoding dynamic strings on both server (`<%: %>`, `HttpUtility.UrlEncode`) and client (`escapeHtml()`, `textContent`).
2. **Why is it used?** Protects against session hijacking, database injection, and Cross-Site Scripting (XSS) from user-entered case titles or suspect names.
3. **Where is it used in NETRA?** `Web.config` (L24), `Site.Master` (L322, L381–385), `AIAssistant.aspx` (L67, L83), `NetworkAnalysis.aspx` (L170–174), `CrimeMap.aspx`.
4. **File & Line Number:** `Web.config` (line 24), `Site.Master` (lines 381–385).
5. **Actual Code Example (`Site.Master`, L381–385):**
```javascript
function escapeHtml(s) {
    return String(s || '').replace(/[&<>"']/g, function (c) {
        return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
    });
}
```
6. **Beginner-Friendly Explanation:** `<%:` in Web Forms and `escapeHtml(...)` in JavaScript convert `<script>` into harmless text `&lt;script&gt;`. Meanwhile, `httpOnlyCookies="true"` stops browser JavaScript from reading the session cookie.
7. **What would happen without it?** Entering `<script>alert(1)</script>` into a Case Title or Person Name could execute malicious scripts inside another investigator's browser (Stored XSS).
8. **How to explain in an interview:** *"We enforced defense-in-depth against XSS and SQLi using `HttpOnly` session cookies, Dapper parameterized queries, Web Forms `<%: %>` HTML encoding, and client-side `escapeHtml` / `textContent`."*

---

## 10. Validation Techniques (Client + Server + File Upload Validation)

1. **What is it?** Verifying user inputs both in ASP.NET Validator controls (`RequiredFieldValidator`, `RegularExpressionValidator`, `ValidationGroup`) and in C# server code-behind (`Page.IsValid`, extension/length checks).
2. **Why is it used?** Client validation gives instant feedback; server validation cannot be bypassed with modified HTTP requests.
3. **Where is it used in NETRA?** `Login.aspx` (L216, L230), `ForgotPassword.aspx` (L218–222), `RegisterCase.aspx` (L52, L59, L66, L96), `Settings.aspx` (L44, L50–51), `ImageInvestigation.aspx.cs` (L40–45), `BulkDataImport.aspx.cs` (L38–44).
4. **File & Line Number:** `RegisterCase.aspx` (line 59) + `RegisterCase.aspx.cs` (line 50); `ImageInvestigation.aspx.cs` (lines 16, 40–45).
5. **Actual Code Example (`ImageInvestigation.aspx.cs`, L40–45):**
```csharp
string ext = (Path.GetExtension(fuImage.FileName) ?? "").ToLowerInvariant();
if (!AllowedExtensions.Contains(ext))
{
    ShowMessage("Unsupported file format. Upload .jpg, .jpeg, .png, .bmp, or .gif.", isError: true);
    return;
}
```
6. **Beginner-Friendly Explanation:** Before saving a case or image, ASP.NET checks `Page.IsValid` and C# checks allowed file extensions (`.csv` for bulk import, image extensions for forensics) plus `Path.GetFileName` to prevent path-traversal filenames.
7. **What would happen without it?** Blank records, malformed emails, crashes on `int.Parse`, or arbitrary executable uploads (`.aspx`/`.exe`) could reach `App_Data/Uploads`.
8. **How to explain in an interview:** *"We combined ASP.NET Web Forms Validators with `ValidationGroup` isolation, server-side `Page.IsValid` checks, `int.TryParse` defensive parsing, and strict extension whitelisting + `Path.GetFileName` sanitization on file uploads."*

---

## 11. HTTP Handlers (`IHttpHandler`), Routing (`FriendlyUrls`) & JSON APIs

1. **What is it?** Custom `.ashx` endpoints implementing `IHttpHandler` and `IReadOnlySessionState` for fast JSON responses without Web Forms ViewState overhead, plus `EnableFriendlyUrls()` for clean extensionless URLs.
2. **Why is it used?** Live search typing (`GlobalSearchHandler.ashx`) and AI Assistant chat (`AIAssistantHandler.ashx`) need lightweight JSON without reloading the entire page.
3. **Where is it used in NETRA?** `App_Start/RouteConfig.cs`, `GlobalSearchHandler.ashx.cs`, `AIAssistantHandler.ashx.cs`.
4. **File & Line Number:** `GlobalSearchHandler.ashx.cs` (lines 10–56), `AIAssistantHandler.ashx.cs` (lines 17–36).
5. **Actual Code Example (`GlobalSearchHandler.ashx.cs`, L10–21):**
```csharp
public class GlobalSearchHandler : IHttpHandler, IReadOnlySessionState
{
    public void ProcessRequest(HttpContext context)
    {
        context.Response.ContentType = "application/json";

        if (context.Session == null || context.Session["UserId"] == null)
        {
            context.Response.StatusCode = 401;
            context.Response.Write("{\"error\":\"Unauthorized\"}");
            return;
        }
```
6. **Beginner-Friendly Explanation:** Adding `IReadOnlySessionState` lets the fast JSON handler read `Session["UserId"]` (and return `401` to anonymous callers) without locking the user's ASP.NET session.
7. **What would happen without it?** Every search keystroke would require a full-page Web Forms PostBack, hurting UX and server performance, or an unprotected handler would leak case records.
8. **How to explain in an interview:** *"For interactive JSON endpoints like global search and the AI assistant, we built `IHttpHandler` (`.ashx`) endpoints implementing `IReadOnlySessionState` so they enforce authentication and stream `Newtonsoft.Json` payloads without ViewState overhead."*

---

## 12. Exception Handling & Graceful Degradation

1. **What is it?** Structured `try/catch` handling combined with fallback behavior and `customErrors mode="RemoteOnly"`.
2. **Why is it used?** Non-critical subsystems (audit log failures, optional SMTP, optional OpenAI API calls, corrupted image streams) must not crash the user's workflow or expose stack traces in production.
3. **Where is it used in NETRA?** `Security/AuditService.cs` (L10–19), `AIAssistantHandler.ashx.cs` (L80–108), `ForgotPassword.aspx.cs` (L107–134), `ImageInvestigation.aspx.cs` (L64–96), `BulkDataImport.aspx.cs` (L63–139), `Web.config` (L25).
4. **File & Line Number:** `AIAssistantHandler.ashx.cs` (lines 80–108).
5. **Actual Code Example (`AIAssistantHandler.ashx.cs`, L104–108):**
```csharp
catch (Exception ex)
{
    replyText = BuildFallbackBriefing(prompt, kpis, topCases, matchedCases, matchedPersons, unreadAlerts)
                + $"\n\n(Note: External LLM endpoint returned an error: {ex.Message})";
    mode = "Live NetraDB Fallback";
}
```
6. **Beginner-Friendly Explanation:** If the external AI API key is empty or the network request times out after 25 seconds, NETRA catches the exception and generates a factual briefing straight from SQL Server instead of crashing.
7. **What would happen without it?** An expired AI key or transient SMTP outage would cause HTTP 500 Yellow Screen of Death crashes across the app.
8. **How to explain in an interview:** *"We applied graceful degradation using `try/catch` fallbacks: if external SMTP or the LLM API is unavailable, password reset and AI Assistant seamlessly fall back to local token handling and deterministic `NetraDB` intelligence briefings."*

---

## 13. Binary Image Forensics (EXIF Metadata + SHA-256 Integrity Hashing)

1. **What is it?** Reading raw binary EXIF property tags (`0x010F` Camera Make, `0x0110` Model, `0x9003` DateTimeOriginal, `0x0002`/`0x0004` GPS Rational coordinates) via GDI+ `System.Drawing.Image` and hashing file bytes with `SHA256`.
2. **Why is it used?** Verifies image file integrity (tamper detection via SHA-256) and extracts embedded camera/GPS clues directly on the server.
3. **Where is it used in NETRA?** `ImageInvestigation.aspx.cs`.
4. **File & Line Number:** `ImageInvestigation.aspx.cs` (lines 47–96, 123–152).
5. **Actual Code Example (`ImageInvestigation.aspx.cs`, L131–152):**
```csharp
private static double? ReadGpsCoordinate(System.Drawing.Image img, int coordPropId, int refPropId)
{
    if (!img.PropertyIdList.Contains(coordPropId)) return null;
    PropertyItem item = img.GetPropertyItem(coordPropId);
    if (item?.Value == null || item.Value.Length < 24) return null;

    double degrees = ReadRational(item.Value, 0);
    double minutes = ReadRational(item.Value, 8);
    double seconds = ReadRational(item.Value, 16);
    double coord = degrees + (minutes / 60.0) + (seconds / 3600.0);

    string hemi = ReadAsciiProperty(img, refPropId);
    if (hemi == "S" || hemi == "W") coord = -coord;
    return coord;
}
```
6. **Beginner-Friendly Explanation:** Photos taken on phones store GPS latitude/longitude as three fractions (degrees, minutes, seconds) of 8 bytes each (`24` bytes total). C# decodes those binary fractions and converts Southern/Western hemispheres to negative decimals.
7. **What would happen without it?** Investigators would need external desktop tools to compute image SHA-256 checksums or check whether a photo contains GPS location tags.
8. **How to explain in an interview:** *"In `ImageInvestigation.aspx.cs`, I parse raw EXIF `PropertyItem` tags including 24-byte rational GPS coordinates and compute a SHA-256 digest before optionally logging the forensic summary to `CaseNotes`."*

---

## 14. Frontend Visualization & Master-Page Architecture

1. **What is it?** ASP.NET `MasterPage` (`Site.Master`) + `ContentPlaceHolder` composition paired with server-serialized JSON (`JsonConvert.SerializeObject`) consumed by **Chart.js 4.4.3**, **Leaflet.js 1.9.4**, and custom **SVG DOM rendering**.
2. **Why is it used?** Keeps sidebar/topbar DRY in one file while giving investigators interactive charts, geospatial dark maps, and clickable link graphs.
3. **Where is it used in NETRA?** `Site.Master`, `Default.aspx`, `Analytics.aspx`, `CrimeMap.aspx`, `InvestigationWorkspace.aspx`, `NetworkAnalysis.aspx`, `AppearanceSettings.aspx`.
4. **File & Line Number:** `Default.aspx` (lines 145–175), `CrimeMap.aspx` (lines 155–165), `NetworkAnalysis.aspx` (lines 123–168).
5. **Actual Code Example (`Default.aspx`, L145–156):**
```javascript
var trendLabels = <%= TrendLabelsJson %>;
var trendValues = <%= TrendValuesJson %>;
new Chart(document.getElementById('trendChart').getContext('2d'), {
    type: 'line',
    data: { labels: trendLabels, datasets: [{ label: 'Incidents', data: trendValues, ... }] }
});
```
6. **Beginner-Friendly Explanation:** C# queries SQL Server, converts lists into safe JSON strings with `Newtonsoft.Json`, injects them into the page `<script>`, and Chart.js / Leaflet / SVG draws interactive visuals.
7. **What would happen without it?** Analysts would only see plain HTML tables without spatial awareness or visual trend detection.
8. **How to explain in an interview:** *"We used an ASP.NET Master Page shell for consistent navigation and serialized SQL-aggregated data via `Newtonsoft.Json` to drive Chart.js analytics, Leaflet geospatial maps, and an interactive SVG link-analysis graph."*

---

## 15. LINQ, Lambda Expressions & In-Memory Aggregation

1. **What is it?** Language Integrated Query (`GroupBy`, `Select`, `Where`, `OrderByDescending`, `Take`, `Any`, `FirstOrDefault`) on `IEnumerable<T>` collections.
2. **Why is it used?** Cleanly computes KPIs, percentages, district risk scores, and chart buckets from queried records in a few readable lines.
3. **Where is it used in NETRA?** `Analytics.aspx.cs` (L81–121), `RiskAnalysis.aspx.cs` (L35–55), `NetworkAnalysis.aspx.cs` (L71–73).
4. **File & Line Number:** `RiskAnalysis.aspx.cs` (lines 35–55).
5. **Actual Code Example (`RiskAnalysis.aspx.cs`, L35–43):**
```csharp
return cases.GroupBy(c => string.IsNullOrWhiteSpace(c.District) ? "Bengaluru Urban" : c.District)
    .Select(g =>
    {
        int total = g.Count();
        int crit = g.Count(x => x.Severity == "Critical");
        int high = g.Count(x => x.Severity == "High");
        int score = Math.Min(100, 25 + crit * 25 + high * 15 + total * 5);
        string level = score >= 80 ? "CRITICAL" : (score >= 55 ? "ELEVATED" : "MODERATE");
```
6. **Beginner-Friendly Explanation:** `GroupBy` puts all cases from the same district into groups, and `Select` calculates a risk score (`25 + 25*Critical + 15*High + 5*Total`, capped at 100) for each district.
7. **What would happen without it?** You would write deeply nested `Dictionary<string, List<CrimeCase>>` `foreach` loops across analytics and risk pages.
8. **How to explain in an interview:** *"We used LINQ `GroupBy` and projection queries in `Analytics.aspx.cs` and `RiskAnalysis.aspx.cs` to compute severity distributions, daily incident series, and weighted district risk scores."*

---

## 16. Important Clarifications: Dependency Injection, Async/Await & Testing Status

To remain **100% honest and accurate** in viva/interviews, note how these three topics apply to *this* Web Forms repository:

1. **Dependency Management (Manual Instantiation vs. DI Container):**
   - **No IoC / Dependency Injection container** (`Microsoft.Extensions.DependencyInjection`, Autofac, Ninject) is configured in `Netra.csproj`.
   - Repositories are manually instantiated inside page/handler methods (`var repo = new CaseRepository();`).
   - *How to explain in viva:* *"Because standard .NET Framework 4.8.1 Web Forms defaults to parameterless page instantiation, we used manual repository instantiation (`new CaseRepository()`) to deliver quickly; introducing constructor injection via `HttpRuntime.WebObjectActivator` + interface abstractions (`ICaseRepository`) is a top item in our future roadmap."*
2. **Synchronous vs. Asynchronous Execution:**
   - **No C# `async`/`await` keywords** are used in `.aspx.cs` or `.ashx.cs` (`AIAssistantHandler.ashx.cs` line 97 uses `SharedHttp.SendAsync(httpReq).GetAwaiter().GetResult()` synchronously; `System.Net.Http.HttpClient` is shared as `static readonly` to avoid socket exhaustion).
   - On the **browser side**, `Site.Master` (line 351) and `AIAssistant.aspx` (line 76) perform asynchronous **AJAX `fetch()`** calls against the `.ashx` HTTP handlers so the UI updates without full page reloads.
3. **Testing Mechanism:**
   - **No automated unit/integration test project** exists in `Netra.slnx` / `Netra.csproj`.
   - Verification was performed manually via Visual Studio / IIS Express against LocalDB (`NetraDB_Schema.sql`), exercising login, case workflows, CSV import rollback, EXIF extraction, and role restrictions.
