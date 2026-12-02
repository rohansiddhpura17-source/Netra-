# NETRA — Last-Minute 5-Minute Cheat Sheet

Read this page right before entering the viva room.

---

## 1. 30-Second Intro
> *"NETRA (Neural Threat Intelligence & Response Analytics) is an ASP.NET Web Forms (.NET Framework 4.8.1) and SQL Server decision-support system for authorized investigators. Using a 14-table `NetraDB` schema and Dapper ORM, it unifies case management, Leaflet crime mapping, Chart.js analytics, an interactive SVG person-case network graph, EXIF image forensics, transactional CSV import, and a live-context AI assistant—all protected by PBKDF2-SHA256 authentication, SQL-backed `UserSessions`, RBAC, and `AuditLogs`."*

---

## 2. Core Terms in One Line Each
- **C#:** Programming language.
- **.NET Framework 4.8.1:** Windows runtime & class library running C#.
- **ASP.NET Web Forms:** `.aspx` + `.aspx.cs` event-driven web UI using `ViewState` & server controls.
- **Dapper (`2.1.35`):** Lightweight micro-ORM mapping SQL query results to C# objects over `SqlConnection`.
- **`DbConnectionFactory.cs`:** Static factory reading `"NetraDB"` from `Web.config` (L7–9) and returning an open `SqlConnection`.
- **`BaseAuthenticatedPage.cs`:** Base class overriding `OnInit` (L22) so all 22 protected pages check `Session` + `UserSessions` before `Page_Load`.
- **`PasswordHasher.cs`:** `PBKDF2-SHA256` with `16`-byte random salt, `100,000` iterations, `32`-byte key, and `FixedTimeEquals`.
- **`.ashx` (`IHttpHandler`):** Fast JSON endpoint (`GlobalSearchHandler`, `AIAssistantHandler`) implementing `IReadOnlySessionState` without `ViewState`.

---

## 3. All 14 `NetraDB` Tables at a Glance
- **Auth (3):** `Roles` (`RoleID`), `Users` (`Email UNIQUE`, `RoleID FK`), `UserSessions` (`UserID FK`)
- **Cases (3):** `CaseStatuses` (`StatusID`), `CrimeCases` (`CaseNumber UNIQUE`, `StatusID FK`, `AssignedOfficerID FK`), `CaseNotes` (`CaseID FK`, `UserID FK`)
- **Persons & Graph (3):** `Persons`, `CasePersons` (M:N `CaseID`+`PersonID`), `PersonRelationships` (Self-join `Person1ID`+`Person2ID`)
- **Alerts & Settings (3):** `Alerts`, `NotificationPreferences` (`UserID FK`), `UserPreferences` (`UserID FK UNIQUE`, 1:1)
- **Ops & Security (2):** `BulkDataImports` (`UploadedBy FK`), `AuditLogs` (`UserID FK` nullable)

---

## 4. Honest Traps Checklist (NEVER Bluff These!)
If the examiner asks about any of these, give the **honest, exact answer**:
1. **Custom `abstract` class?** *"Not declared—`BaseAuthenticatedPage` is a concrete `public class` inheriting `Page`."*
2. **`sealed` keyword?** *"Not used in NETRA; our utility classes use `static class`, which also prevents inheritance."*
3. **Custom `interface` declarations?** *"No custom interfaces declared, but our `.ashx` handlers implement `IHttpHandler` and `IReadOnlySessionState`, and transactional methods take `IDbConnection` & `IDbTransaction`."*
4. **Custom `delegate` declarations?** *"No custom `delegate` declared; Web Forms event handlers (`btnSignIn_Click`) and LINQ lambdas use delegates internally."*
5. **Custom method overloading?** *"No custom overloads; we used optional parameters (`existingConn = null, tx = null` in `CreateCase`) and called overloaded .NET methods."*
6. **`SqlCommand` / `SqlDataReader` / `SqlDataAdapter` / `DataSet`?** *"`SqlCommand` & `SqlDataReader` run internally inside Dapper; we directly use `SqlConnection` and `DataTable` (`Reports.aspx.cs`), and we do NOT use `SqlDataAdapter` or `DataSet`."*
7. **Unit Tests / DI Container / `async-await`?** *"This `.NET Framework 4.8.1` Web Forms submission has no automated test suite, uses manual repository instantiation (`new CaseRepository()`), and runs synchronous Dapper queries (with browser `fetch()` AJAX to `.ashx`)."*

---

## 5. Top 12 "Examiner Says: Show Me in Code" Jump List
1. **DB Connection String:** `Web.config` (L7–9) + `DAL/DbConnectionFactory.cs` (L9–20)
2. **Primary & Foreign Keys:** `NetraDB_Schema.sql` (`CrimeCases` L79–95, `CasePersons` L123–129)
3. **SQL JOIN + Parameters:** `DAL/Repositories/CaseRepository.cs` (`GetCases`, L20–51)
4. **Transactions (`Commit`/`Rollback`):** `BulkDataImport.aspx.cs` (L60–140)
5. **Inheritance & Method Overriding:** `Security/BaseAuthenticatedPage.cs` (`: Page` L8, `override OnInit` L22)
6. **RBAC Role Check:** `Security/BaseAuthenticatedPage.cs` (`RequireRole` L42) + `UserManagement.aspx.cs` (L16)
7. **PBKDF2 Hashing:** `Security/PasswordHasher.cs` (`HashPassword` L14–32, `FixedTimeEquals` L97–108)
8. **Global Search Trace:** `Site.Master` (L315, L343–390) → `GlobalSearchHandler.ashx.cs` (L10–55)
9. **Dashboard Charts & LINQ:** `Default.aspx.cs` (L25–55) & `Analytics.aspx.cs` (`LoadAnalytics`, L61–122)
10. **Risk Formula & Network SVG:** `RiskAnalysis.aspx.cs` (L41) & `NetworkAnalysis.aspx.cs` (`BuildGraph` L60–128)
11. **EXIF GPS Parsing & `using`:** `ImageInvestigation.aspx.cs` (L66–89, L131–152)
12. **My Settings DB Persistence:** `Settings.aspx.cs`, `SecuritySettings.aspx.cs`, `NotificationSettings.aspx.cs`, `AppearanceSettings.aspx.cs`, `SystemPreferences.aspx.cs`
