# NETRA — Honest Limitations & Future Improvements

Based on a direct inspection of the final `.NET Framework 4.8.1` Web Forms submission (`50ab568`), below are the verified architectural limitations and high-impact engineering improvements for future versions.

---

## 1. Automated Unit & Integration Test Suite
- **Current State:** No automated test project exists in `Netra.slnx`.
- **Improvement:** Add an xUnit/NUnit test project covering `PasswordHasher` (PBKDF2 generation, legacy SHA-256 upgrade, timing check), `RiskAnalysis` scoring math, CSV quote parsing (`BulkDataImport.ParseCsvLine`), and repository integration tests against an isolated test DB.

## 2. Asynchronous Database & HTTP I/O (`async` / `await`)
- **Current State:** Repository queries use synchronous Dapper (`conn.Query`, `conn.Execute`) and `AIAssistantHandler.ashx.cs` line 97 blocks synchronously via `.GetAwaiter().GetResult()`.
- **Improvement:** Migrate Dapper calls to `QueryAsync<T>` / `ExecuteAsync` and implement `HttpTaskAsyncHandler` for `.ashx` endpoints + `RegisterAsyncTask(new PageAsyncTask(...))` on Web Forms pages to prevent IIS thread-pool starvation under concurrent users.

## 3. Cross-Platform Modernization (.NET 8/10 LTS + EF Core / Dapper)
- **Current State:** Targets `.NET Framework 4.8.1` Web Forms and GDI+ `System.Drawing.Image`, tying builds and runtime exclusively to Windows + IIS.
- **Improvement:** Port to cross-platform **ASP.NET Core LTS** (as explored in the independent `rohansiddhpura17-source/NETRA` MVC prototype) and replace `System.Drawing` EXIF reading with cross-platform `MetadataExtractor` or `SixLabors.ImageSharp` so the app builds and runs natively on macOS, Linux Docker containers, and Windows.

## 4. Dependency Injection & Repository Interfaces
- **Current State:** Pages instantiate concrete repositories directly (`new CaseRepository()`).
- **Improvement:** Extract `ICaseRepository`, `IPersonRepository`, `IUserRepository`, `IAuditRepository`, `ISettingsRepository`, `IAlertRepository` and wire an IoC container (`HttpRuntime.WebObjectActivator` in Web Forms or built-in DI in ASP.NET Core) for testability and loose coupling.

## 5. Security & Upload Hardening
- **Current State:**
  - `.ashx` handlers check `Session["UserId"]`, but lack CSRF anti-forgery token validation (`POST AIAssistantHandler.ashx`) and rate limiting.
  - `FileUpload` validates extensions (`.jpg`/`.png`/`.csv`), but does not inspect magic bytes/file headers or enforce strict byte-size caps per upload in C#.
  - Password recovery (`ForgotPassword.aspx.cs` L65–66) pre-fills the reset token in the UI if SMTP is unconfigured (convenient for offline demos, unsafe in public environments).
- **Improvement:** Add CSRF tokens (`AntiForgery` / `ViewStateUserKey`), magic-byte MIME validation on uploads, `Environment` gating so reset tokens are never echoed in Production, and `Web.config` / environment-variable secret injection (never committing API keys).

## 6. Schema & Query Optimization
- **Current State:**
  - `Alerts` (`NetraDB_Schema.sql` L145–153) has no foreign key (`CrimeCaseID`) linking an alert directly to a `CrimeCase`, relying on text matching in titles/messages.
  - `CrimeCases`, `Persons`, and `AuditLogs` only rely on PK/UNIQUE indexes; `IncidentDate`, `District`, `Severity`, and `AuditLogs(Timestamp)` lack non-clustered indexes.
  - Only `AuditLogs` is paginated (`OFFSET/FETCH`); `CrimeCases`, `PersonsDirectory`, and `Alerts` bind all matching rows at once.
- **Improvement:** Add `CrimeCaseID INT NULL FOREIGN KEY REFERENCES CrimeCases(CaseID)` to `Alerts`, add non-clustered indexes on frequently filtered/sorted columns, and paginate `CrimeCases` and `PersonsDirectory`.
