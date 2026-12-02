# NETRA — Code Explanation (File-by-File Walkthrough)

This guide walks through the core C# files in NETRA line by line so you can understand how data flows from browser click to SQL Server and back.

---

## 1. `DAL/DbConnectionFactory.cs` — Central Database Connection (22 lines)

- **Lines 11–15:** Looks up `<add name="NetraDB" ... />` in `Web.config` via `ConfigurationManager.ConnectionStrings["NetraDB"]` and throws a clear `InvalidOperationException` if missing.
- **Lines 17–19:** Constructs `new SqlConnection(connSetting.ConnectionString)`, opens it immediately (`connection.Open()`), and returns it so every repository wraps it in `using (var conn = DbConnectionFactory.CreateOpenConnection())`.

---

## 2. `Security/PasswordHasher.cs` — Password Security (110 lines)

- **Lines 9–12:** Configures `SaltSize = 16` bytes, `KeySize = 32` bytes (256-bit), `Iterations = 100000`, and prefix `"PBKDF2$SHA256$"`.
- **Lines 14–32 (`HashPassword`):** Generates 16 cryptographic random bytes (`RandomNumberGenerator.Create()`), derives a 32-byte key with `Rfc2898DeriveBytes(..., HashAlgorithmName.SHA256)`, and formats `"PBKDF2$SHA256$100000$<saltB64>$<hashB64>"`.
- **Lines 34–95 (`VerifyPassword`):**
  - If `storedHash` starts with `"PBKDF2$SHA256$"`, splits by `$`, parses iteration count and Base64 byte arrays, recomputes PBKDF2, sets `needsUpgrade = true` if `iterations < 100000`, and compares using `FixedTimeEquals`.
  - Lines 73–92 handle legacy 64-char hex SHA-256 hashes for backward compatibility, setting `needsUpgrade = true` so `Login.aspx.cs` upgrades them on first login.
- **Lines 97–108 (`FixedTimeEquals`):** Loops across all bytes using bitwise XOR (`diff |= a[i] ^ b[i]`) without returning early, preventing timing attacks.

---

## 3. `Security/BaseAuthenticatedPage.cs` — Page Guard & RBAC (62 lines)

- **Lines 10–20:** Typed convenience properties (`CurrentUserId`, `CurrentSessionId`, `CurrentUserRole`, `CurrentUserName`, `IsAdmin`) safely reading ASP.NET `Session`.
- **Lines 22–40 (`OnInit`):** Runs before `Page_Load`. If `Session` lacks `UserId`/`SessionId`, redirects to `~/Login.aspx`. Otherwise calls `UserRepository.ValidateAndTouchSession(...)` which updates `UserSessions.LastActive = GETDATE()` only if both `UserSessions.IsActive = 1` AND `Users.IsActive = 1`. If `0` rows matched, clears & abandons session and redirects to login.
- **Lines 42–55 (`RequireRole`):** Checks if `CurrentUserRole` matches any allowed role (treating `"Admin"` and `"Administrator"` equivalently). On failure, writes `UNAUTHORIZED_ACCESS` to `AuditLogs` and redirects to `~/Default.aspx?error=forbidden`.

---

## 4. `Security/AuditService.cs` — Safe Audit Logging (34 lines)

- **Lines 8–20 (`Log`):** Resolves client IP, instantiates `AuditRepository`, and inserts the audit record inside a `try/catch` block so a transient logging failure never crashes login or case saving.
- **Lines 22–32 (`GetClientIp`):** Checks `HTTP_X_FORWARDED_FOR` first (taking the first proxy IP), then `request.UserHostAddress`, normalizing IPv6 loopback `"::1"` to `"127.0.0.1"`.

---

## 5. `Login.aspx.cs` — Sign-In & Session Establishment (73 lines)

- **Lines 10–17:** Redirects already-authenticated users straight to `Default.aspx` without re-rendering login.
- **Lines 19–41:** Validates `Page.IsValid`, fetches user + role via `UserRepository.GetByEmailOrName(identifier)`, rejects missing/inactive accounts, and verifies password with `PasswordHasher.VerifyPassword`. Logs `LOGIN_FAILED` on errors.
- **Lines 43–48:** If `needsUpgrade` is `true`, hashes the verified password with PBKDF2-SHA256, updates `Users.PasswordHash`, and logs `PASSWORD_HASH_UPGRADED`.
- **Lines 50–67:** Creates a `UserSessions` row (`CreateSession`), calculates 1–2 character avatar initials, populates `Session` keys (`UserId`, `SessionId`, `UserName`, `UserEmail`, `UserInitials`, `Role`), logs `USER_LOGIN`, and redirects to `~/Default.aspx`.

---

## 6. `DAL/Repositories/CaseRepository.cs` — Case CRUD & Aggregations (295 lines)

- **Lines 20–51 (`GetCases`):** Dynamically filters by `Search`, `CrimeType`, `Severity`, `StatusID`, `District`, and date range using parameterized SQL (`@Search IS NULL OR ...`). Values starting with `"All"` (e.g., `"All Districts"`) are normalized to `null`.
- **Lines 83–117 (`CreateCase`):** Supports both standalone execution (`using (var conn = ...)`) and external transactional execution (`existingConn != null`, passing `tx`) for `BulkDataImport`. Uses `SELECT CAST(SCOPE_IDENTITY() AS INT)` to return the new `CaseID`.
- **Lines 195–219 (`GetDashboardKpis`):** Fetches all 6 dashboard KPIs (`TotalCases`, `OpenCases`, `ClosedCases`, `HighSeverityCases`, `ActiveAlerts`, `TotalPersons`) in **a single SQL round-trip** using scalar subqueries.
- **Lines 269–293 (`GetMonthlyCaseSeries`):** Groups incidents by `FORMAT(IncidentDate, 'yyyy-MM')` over the past `months` and zero-fills missing months in C# so Chart.js always renders a continuous 6-month axis.

---

## 7. `BulkDataImport.aspx.cs` — Transactional CSV Pipeline (206 lines)

- **Lines 31–50:** Checks file presence and `.csv` extension, saves a timestamped copy inside `~/App_Data/Uploads` using `Path.GetFileName` to strip directory traversal.
- **Lines 60–140:** Opens one `SqlConnection` and calls `conn.BeginTransaction()`. Iterates through `lines`, parses quoted fields via `ParseCsvLine` (L171–195), skips optional header rows (`IsHeaderRow`), inserts into `CrimeCases` or `Persons` using `(conn, tx)`, tracks `success` vs `failed`, and calls `tx.Commit()` (or `tx.Rollback()` on batch exception).
- **Lines 142–155:** Persists the batch audit summary in `BulkDataImports` and `AuditLogs`.

---

## 8. `ImageInvestigation.aspx.cs` — Binary EXIF & SHA-256 Forensics (163 lines)

- **Lines 40–57:** Enforces image extension whitelist (`.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`), computes lowercase hex `SHA256` hash of `fileBytes`, and archives the image in `~/App_Data/Uploads`.
- **Lines 64–96:** Loads `System.Drawing.Image.FromStream(ms)` to inspect width/height and extract EXIF tags (`0x010F` Make, `0x0110` Model, `0x9003`/`0x0132` Timestamp, `0x0002`/`0x0004` GPS coordinates).
- **Lines 98–120:** Embeds a `data:<mime>;base64,...` preview URL on `imgPreview`, binds UI labels, and if a `CaseID` was selected, appends a `[IMAGE FORENSICS]` note to `dbo.CaseNotes` and logs `IMAGE_ANALYZED`.

---

## 9. `AIAssistantHandler.ashx.cs` — Context-Aware JSON Handler (164 lines)

- **Lines 26–35:** Sets `ContentType = "application/json"` and checks `context.Session["UserId"]`, returning HTTP `401` if unauthenticated.
- **Lines 52–69:** Queries `CaseRepository`, `AlertRepository`, and `PersonRepository` to assemble a real-time textual `NetraDB Live Snapshot` matching the user's `prompt`.
- **Lines 71–114:** If `AIAssistantApiKey` is set in `Web.config`, sends a `POST` request to the configured OpenAI-compatible endpoint with `Authorization: Bearer ...` and extracts `choices[0].message.content`. If unconfigured or an error occurs, falls back to `BuildFallbackBriefing(...)` (L120–160).
- **Lines 116–117:** Audits `AI_ASSISTANT_QUERY` and writes `{ reply, mode }` JSON.
