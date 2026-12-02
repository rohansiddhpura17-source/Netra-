# NETRA — Placement & Technical Interview Guide

## 1. Elevator Pitches (1-Minute vs. 3-Minute)

### 60-Second Pitch (Screening / HR / Quick Intro)
> *"NETRA stands for Neural Threat Intelligence & Response Analytics—a full-stack ASP.NET Web Forms and SQL Server decision-support platform built by our 3-member B.Tech team. It unifies crime case management, geospatial incident mapping with Leaflet.js, trend analytics with Chart.js, an interactive SVG suspect-relationship graph, EXIF image forensics, transactional bulk CSV ingestion, and a context-aware AI assistant—all secured with PBKDF2-SHA256 authentication, SQL-tracked sessions, RBAC, and audit logging."*

### 3-Minute Technical Pitch (Technical Round)
> *"In NETRA, we built a 3-layer architecture in C# on .NET Framework 4.8.1 backed by a 14-table SQL Server database (`NetraDB`). Rather than scaffolding automatic ORM queries everywhere, we used Dapper 2.1.35 with parameterized T-SQL across six domain repositories and a centralized `DbConnectionFactory`. Every protected page inherits `BaseAuthenticatedPage`, which validates active `UserSessions` rows in `OnInit` before any page logic executes and enforces role checks via `RequireRole`.*  
> *My primary ownership covered the Persons & Suspect Network graph (`PersonsDirectory`, `PersonProfile`, `NetworkAnalysis`), binding the Dashboard KPIs, `Analytics`, and `RiskAnalysis` scoring modules to live SQL queries, and building + persisting the complete User Profile, Security Sessions, Notifications, Appearance, and System Preferences suite."*

---

## 2. STAR Stories Grounded in Your Actual Commits

### STAR Story 1: Replacing Static UI with Live End-to-End SQL Data & Graphs (`f9dd4bd`, `3de122c`)
- **Situation:** Mid-semester UI screens for Dashboard, Analytics, Risk Analysis, Persons Directory, and Network Analysis used static markup and placeholder values.
- **Task:** Connect all analytical dashboards, suspect profiles, and relationship graphs to live `NetraDB` SQL Server queries without breaking existing UI layouts.
- **Action:**
  - In `Default.aspx.cs` and `Analytics.aspx.cs`, integrated `CaseRepository` aggregations (`GetDashboardKpis`, `GetMonthlyCaseSeries`) and LINQ grouping to serialize dynamic Chart.js JSON datasets.
  - In `RiskAnalysis.aspx.cs`, implemented weighted district risk scoring (`Math.Min(100, 25 + crit * 25 + high * 15 + total * 5)`) and escaped CSV export.
  - In `NetworkAnalysis.aspx.cs`, combined `Persons`, `CrimeCases`, `PersonRelationships`, and `CasePersons` into a unified `GraphJson` payload for interactive SVG rendering.
- **Result:** Every chart, KPI card, risk table, and SVG network node reflects live SQL updates immediately when new cases, persons, or links are created.

### STAR Story 2: Multi-Module User Security & Preference Persistence (`c1354bf`, `2a08f29`, `59cad6b`, `1c217f9`)
- **Situation:** Users needed profile management, password updates with 2FA controls, active session revocation, and theme/locale preferences stored reliably per account.
- **Task:** Design and connect 5 interdependent settings modules (`Settings`, `SecuritySettings`, `NotificationSettings`, `AppearanceSettings`, `SystemPreferences`) to SQL Server.
- **Action:**
  - Enforced server-side validation (`ValidationGroup`, password length/confirmation checks) and PBKDF2-SHA256 verification on password changes (`SecuritySettings.aspx.cs` L54–62).
  - Implemented per-session revocation and "Revoke All Other Sessions" against `UserSessions`.
  - Used idempotent `IF EXISTS ... UPDATE ... ELSE INSERT` upserts and auto-provisioning in `SettingsRepository` so first-time users never hit null-reference errors.
- **Result:** Seamless profile/session/preference persistence with every sensitive change (`PASSWORD_CHANGED`, `SESSION_REVOKED`, `2FA_UPDATED`) recorded in `AuditLogs`.

---

## 3. Tough Questions Interviewers Often Ask (and Honest Answers)

1. **"Why Web Forms instead of ASP.NET Core MVC or React?"**  
   *Answer:* Our team targeted rapid delivery inside Visual Studio + IIS Express (.NET Framework 4.8.1) using server-side postback controls and Dapper. However, keeping SQL inside `DAL/Repositories` and JSON inside `.ashx` handlers means the data layer is cleanly isolated—and I also explored ASP.NET Core 10 MVC / EF Core in a separate prototype (`rohansiddhpura17-source/NETRA`), so I understand both paradigms and the migration trade-offs.

2. **"You don't have a DI container or automated unit test project here—how would you fix that in production?"**  
   *Answer:* Extract interfaces (`ICaseRepository`, `IUserRepository`), wire an IoC container via `HttpRuntime.WebObjectActivator` in Web Forms (or migrate to ASP.NET Core DI), switch Dapper calls to `QueryAsync`/`ExecuteAsync`, and add an xUnit/NUnit test suite covering `PasswordHasher`, `RiskAnalysis` formulas, and repository integration tests.

3. **"How do you defend against Stored XSS when Chart.js, Leaflet, or Global Search renders database strings?"**  
   *Answer:* In markup we use `<%: %>` HTML-encoding; in `Site.Master` (L381) and `NetworkAnalysis.aspx` (L170) we pass strings through `escapeHtml()` before assembling HTML; in `AIAssistant.aspx` (L67, L83) we assign `.textContent` instead of `.innerHTML`.

4. **"What happens if someone disables cookies or steals an admin session ID?"**  
   *Answer:* `<httpCookies httpOnlyCookies="true" />` prevents JavaScript from reading the session cookie. If a session ID is compromised or a user is deactivated, `SecuritySettings.aspx` (`btnRevokeOthers_Click`) or `UserManagement` deactivation sets `UserSessions.IsActive = 0`, and `BaseAuthenticatedPage.OnInit` rejects the next request immediately.

---

## 4. Resume Bullet Points (Verified Against Actual Code)

- Built multi-module **ASP.NET Web Forms (.NET Framework 4.8.1)** & **SQL Server (`NetraDB`)** crime intelligence platform using **Dapper ORM** across a 14-table relational schema.
- Engineered live KPI & Chart.js analytics pipelines (`Default.aspx.cs`, `Analytics.aspx.cs`), weighted district risk scoring + CSV export (`RiskAnalysis.aspx.cs`), and an interactive **SVG Link-Analysis graph** (`NetworkAnalysis.aspx.cs`).
- Implemented SQL-backed user profile, PBKDF2 password updates, 2FA toggles, active `UserSessions` revocation, and idempotent notification/UI preference persistence (`SettingsRepository`, `UserRepository`) with audit trail logging.
