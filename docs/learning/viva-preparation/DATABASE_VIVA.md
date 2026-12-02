# NETRA — Database Viva Guide (`NetraDB`, ADO.NET & Dapper)

Database connectivity and SQL are the **highest-priority** viva topics. Every line number, table name, and SQL query below comes directly from `Web.config`, `DAL/DbConnectionFactory.cs`, `NetraDB_Schema.sql`, `BulkDataImport.aspx.cs`, and the 6 classes in `DAL/Repositories/`.

---

## 1. How the Database Connects to NETRA

Database connectivity works in **3 simple steps**:

1. **`Web.config` (Lines 7–9)** stores the named connection string `"NetraDB"`:
```xml
<connectionStrings>
  <add name="NetraDB"
       connectionString="Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=NetraDB;Integrated Security=True;MultipleActiveResultSets=True;TrustServerCertificate=True;"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```
2. **`DAL/DbConnectionFactory.cs` (Lines 7–21)** reads `"NetraDB"` using `ConfigurationManager.ConnectionStrings["NetraDB"]`, creates a `SqlConnection`, opens it, and returns it:
```csharp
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
```
3. **Every Repository (`DAL/Repositories/*.cs`)** opens and auto-closes the connection with a `using` block and executes Dapper queries (`conn.Query<T>`, `conn.Execute`, `conn.ExecuteScalar<int>`).

### Every Connection String Parameter Explained
| Parameter | Meaning in Simple English |
| :--- | :--- |
| `Data Source=(localdb)\MSSQLLocalDB` | Which SQL Server instance to connect to (Visual Studio's local SQL Server Express LocalDB). |
| `Initial Catalog=NetraDB` | Which database inside that server to open (`NetraDB`). |
| `Integrated Security=True` | Use current Windows user credentials (Windows Authentication) instead of typing a SQL username/password in `Web.config`. |
| `MultipleActiveResultSets=True` | Allows more than one open result stream on the same connection if needed. |
| `TrustServerCertificate=True` | Accepts the local/self-signed TLS certificate of LocalDB without failing encrypted handshake. |
| `providerName="System.Data.SqlClient"` | Tells .NET to use the SQL Server ADO.NET provider. |

---

## 2. ADO.NET vs Dapper — What NETRA Actually Uses vs Theoretical Concepts

Examiners often ask: *"Which ADO.NET classes did you use?"* Be **100% honest**—here is the exact truth in NETRA:

| Component | What It Is | Used Directly in NETRA? | Where / How |
| :--- | :--- | :--- | :--- |
| **`SqlConnection`** | Represents an open connection to SQL Server | **YES (Directly)** | `DAL/DbConnectionFactory.cs` (L17) |
| **`IDbConnection` & `IDbTransaction`** | Standard ADO.NET connection/transaction interfaces | **YES (Directly)** | `BulkDataImport.aspx.cs` (L60–61), `CaseRepository.CreateCase` (L83), `PersonRepository.CreatePerson` (L49) |
| **`DataTable` / `DataRow` / `DataColumn`** | In-memory disconnected ADO.NET table structure | **YES (Directly, UI binding)** | `Reports.aspx.cs` (L22–112) builds a `DataTable` from Dapper lists to bind `gvReport` (`GridView`) and export CSV |
| **`Dapper` (`2.1.35`)** | Lightweight Micro-ORM extension methods on `IDbConnection` | **YES (Primary Query Tool)** | All 6 files in `DAL/Repositories/` (`Query<T>`, `QueryFirstOrDefault<T>`, `Execute`, `ExecuteScalar<int>`) |
| **`SqlCommand`** | Executes raw SQL queries/stored procs on `SqlConnection` | **Indirect (Inside Dapper)** | Dapper creates, parameterizes, and executes `SqlCommand` under the hood; we don't write `new SqlCommand()` manually |
| **`SqlDataReader`** | Fast forward-only row-by-row reader | **Indirect (Inside Dapper)** | Dapper reads via `SqlDataReader` internally and maps columns into C# POCOs |
| **`SqlDataAdapter` & `DataSet`** | Disconnected batch adapter filling multi-table `DataSet` objects | **NO (Not used)** | Mention honestly: *"We used Dapper + typed POCO lists instead of `SqlDataAdapter`/`DataSet`, though we know `DataAdapter` bridges `SqlConnection` and `DataSet` in classic ADO.NET."* |

### Why Dapper Over Raw `SqlDataReader` or Entity Framework?
1. **Vs. Raw `SqlCommand`/`SqlDataReader`:** Eliminates repetitive `reader["Column"]` casting and boilerplate parameter setup (`cmd.Parameters.AddWithValue`).
2. **Vs. Entity Framework:** Gives us full control over exact T-SQL (`JOIN`, `OFFSET/FETCH`, `IF EXISTS`), minimal memory footprint, and near-raw ADO.NET speed.

---

## 3. Complete ER Diagram (All 14 Tables in `NetraDB_Schema.sql`)

```mermaid
erDiagram
    Roles ||--o{ Users : "RoleID"
    Users ||--o{ UserSessions : "UserID"
    Users ||--|| UserPreferences : "UserID (UNIQUE)"
    Users ||--o{ NotificationPreferences : "UserID"
    Users ||--o{ CrimeCases : "AssignedOfficerID"
    Users ||--o{ CaseNotes : "UserID"
    Users ||--o{ BulkDataImports : "UploadedBy"
    Users ||--o{ AuditLogs : "UserID (nullable)"
    CaseStatuses ||--o{ CrimeCases : "StatusID"
    CrimeCases ||--o{ CaseNotes : "CaseID"
    CrimeCases ||--o{ CasePersons : "CaseID"
    Persons ||--o{ CasePersons : "PersonID"
    Persons ||--o{ PersonRelationships : "Person1ID"
    Persons ||--o{ PersonRelationships : "Person2ID"
    Alerts {
        int AlertID PK
        nvarchar Title
        nvarchar Severity
        bit IsRead
    }
```

---

## 4. All 14 Database Tables, Keys, Constraints & Purpose

Verified directly from `NetraDB_Schema.sql` (lines 35–216):

| # | Table | Primary Key | Foreign Key(s) & Unique/Default Constraints | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `Roles` (L35) | `RoleID` (`IDENTITY`) | `RoleName` `UNIQUE NOT NULL` | Master lookup of 3 system roles (`Administrator`, `Intelligence Analyst`, `Investigating Officer`). |
| 2 | `Users` (L42) | `UserID` (`IDENTITY`) | `FK RoleID -> Roles`; `Email UNIQUE`; `IsActive DEFAULT 1`, `TwoFactorEnabled DEFAULT 1` | User credentials (`PasswordHash`), RBAC role, 2FA config, and reset tokens (`ResetToken`, `ResetTokenExpiry`). |
| 3 | `UserSessions` (L59) | `SessionID` (`IDENTITY`) | `FK UserID -> Users`; `IsCurrentSession DEFAULT 0`, `IsActive DEFAULT 1` | Tracks active login sessions in SQL so sessions can be verified or revoked remotely. |
| 4 | `CaseStatuses` (L74) | `StatusID` (`IDENTITY`) | `StatusName UNIQUE NOT NULL` | Lookup table (`Active Investigation`, `Under Review`, `Closed`, `Pending Ingestion`). |
| 5 | `CrimeCases` (L79) | `CaseID` (`IDENTITY`) | `CaseNumber UNIQUE`; `FK StatusID -> CaseStatuses`; `FK AssignedOfficerID -> Users` (nullable); `Latitude/Longitude DECIMAL(9,6)` | Core crime records with type, severity, district, coordinates, date, and investigator. |
| 6 | `CaseNotes` (L97) | `NoteID` (`IDENTITY`) | `FK CaseID -> CrimeCases`; `FK UserID -> Users` | Chronological investigation notes, uploaded evidence notices, and EXIF forensic summaries. |
| 7 | `Persons` (L109) | `PersonID` (`IDENTITY`) | `RiskLevel DEFAULT 'Medium'` | Suspects, victims, witnesses, and persons of interest with alias, national ID, risk, photo path. |
| 8 | `CasePersons` (L123) | `CasePersonID` (`IDENTITY`) | `FK CaseID -> CrimeCases`; `FK PersonID -> Persons`; `RoleInCase DEFAULT 'Suspect'` | Many-to-many junction table linking multiple persons to multiple cases with their role. |
| 9 | `PersonRelationships` (L131) | `RelationshipID` (`IDENTITY`) | `FK Person1ID -> Persons`; `FK Person2ID -> Persons`; `StrengthScore DECIMAL(3,2) DEFAULT 0.50` | Self-referencing edge table powering the Network & Link Analysis graph. |
| 10 | `Alerts` (L145) | `AlertID` (`IDENTITY`) | `Severity DEFAULT 'High'`, `IsRead DEFAULT 0` (No FK; standalone alerts) | Operational alerts generated automatically on High/Critical cases or manually via Alerts page. |
| 11 | `NotificationPreferences` (L155) | `PreferenceID` (`IDENTITY`) | `FK UserID -> Users`; bit toggles default `1`/`0`, `EmailFrequency DEFAULT 'Immediately'` | Stores per-user alert category subscriptions and delivery channels. |
| 12 | `UserPreferences` (L172) | `UserPrefID` (`IDENTITY`) | `FK UserID -> Users UNIQUE` (1-to-1); defaults `'dark'`, `'#00d2ff'`, `'compact'` | Stores per-user UI theme, accent hex, density, default filters, language, and timezone. |
| 13 | `BulkDataImports` (L195) | `ImportID` (`IDENTITY`) | `FK UploadedBy -> Users`; `Total/Successful/FailedRecords DEFAULT 0` | Logs batch CSV ingestion summaries and outcomes (`Completed`, `Completed with Warnings`, `Rolled Back`). |
| 14 | `AuditLogs` (L207) | `LogID` (`IDENTITY`) | `FK UserID -> Users` (nullable for failed anonymous attempts) | Immutable security & activity audit log (`Action`, `Module`, `IPAddress`, `Details`, `Timestamp`). |

---

## 5. Normalization & SQL Joins

### Normalization in `NetraDB`
- **1NF (Atomic Values):** Every column holds one scalar value (e.g., `Users.FullName`, `CrimeCases.Severity`, `CrimeCases.Latitude`).
- **2NF / 3NF (Eliminating Repeating Groups & Transitive Dependencies):**
  - Instead of typing `"Administrator"` or `"Active Investigation"` into thousands of rows (risking typos like `"Adminstrator"`), `Roles` and `CaseStatuses` are separated into lookup tables referenced by `RoleID` and `StatusID`.
  - Many-to-many links (`CrimeCases <-> Persons`) use a dedicated `CasePersons` bridge table (`NetraDB_Schema.sql` L123) instead of storing comma-separated suspect IDs in `CrimeCases`.
  - Per-user UI settings live in `UserPreferences` (`UNIQUE UserID`, 1-to-1) rather than bloating the `Users` authentication table.

### Actual SQL Joins in NETRA
1. **`INNER JOIN` + `LEFT JOIN` (`CaseRepository.cs`, L22–26):**
```sql
SELECT c.*, s.StatusName, u.FullName AS AssignedOfficerName
FROM dbo.CrimeCases c
INNER JOIN dbo.CaseStatuses s ON c.StatusID = s.StatusID
LEFT JOIN dbo.Users u ON c.AssignedOfficerID = u.UserID
```
*Why `INNER` on `CaseStatuses` and `LEFT` on `Users`?* Every `CrimeCase` **must** have a `StatusID` (`NOT NULL`), so `INNER JOIN` always matches. However, `AssignedOfficerID` is **nullable** (`INT NULL`), so `LEFT JOIN` guarantees unassigned cases still appear (`AssignedOfficerName` = `NULL`) instead of vanishing!
2. **`LEFT JOIN` + `COALESCE` (`AuditRepository.cs`, L45–47):**
```sql
SELECT l.*, COALESCE(u.FullName, 'System') AS UserName
FROM dbo.AuditLogs l
LEFT JOIN dbo.Users u ON l.UserID = u.UserID
```
Because failed login attempts pass `userId = null`, `LEFT JOIN` retains those security records and `COALESCE` displays `'System'`.

---

## 6. Real CRUD Operations in NETRA (Actual SQL Queries)

- **CREATE (`CaseRepository.CreateCase`, L85–90):**
```sql
INSERT INTO dbo.CrimeCases
    (CaseNumber, Title, Description, CrimeType, Severity, StatusID, District, LocationSector, Latitude, Longitude, IncidentDate, AssignedOfficerID, CreatedAt, UpdatedAt)
VALUES
    (@CaseNumber, @Title, @Description, @CrimeType, @Severity, @StatusID, @District, @LocationSector, @Latitude, @Longitude, @IncidentDate, @AssignedOfficerID, GETDATE(), GETDATE());
SELECT CAST(SCOPE_IDENTITY() AS INT);
```
`SCOPE_IDENTITY()` returns the new `CaseID` safely within the current session/scope so `RegisterCase.aspx.cs` can immediately insert notes, `CasePersons`, and alerts.

- **READ with Dynamic Filters & Pagination (`AuditRepository.GetLogs`, L36–50):**
```sql
SELECT l.*, COALESCE(u.FullName, 'System') AS UserName
FROM dbo.AuditLogs l
LEFT JOIN dbo.Users u ON l.UserID = u.UserID
WHERE (@Search IS NULL OR l.Action LIKE @SearchLike OR ...)
  AND (@Module IS NULL OR l.Module = @Module)
ORDER BY l.Timestamp DESC, l.LogID DESC
OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY
```

- **UPDATE (`CaseRepository.UpdateCaseStatus`, L121 & `SettingsRepository` Upsert, L33–52):**
```sql
UPDATE dbo.CrimeCases SET StatusID = @StatusID, UpdatedAt = GETDATE() WHERE CaseID = @CaseID
```
And idempotent upsert in `SettingsRepository.SaveNotificationPreferences`:
```sql
IF EXISTS (SELECT 1 FROM dbo.NotificationPreferences WHERE UserID = @UserID)
BEGIN
    UPDATE dbo.NotificationPreferences SET HighRiskAreaAlerts = @HighRiskAreaAlerts, ... WHERE UserID = @UserID;
END
ELSE
BEGIN
    INSERT INTO dbo.NotificationPreferences (UserID, HighRiskAreaAlerts, ...) VALUES (@UserID, ...);
END
```

- **DEACTIVATE / SOFT-DELETE (Instead of Hard `DELETE`):**
In a crime-intelligence system, hard-deleting users or cases would destroy foreign keys and forensic audit trails. Therefore, NETRA intentionally avoids hard `DELETE` and instead sets `IsActive = 0` (`UserRepository.SetUserActiveStatus`, L127–131) and revokes sessions (`UserSessions.IsActive = 0`, L246).

---

## 7. Parameterized Queries & SQL Injection Prevention

- **Unsafe (Never done in NETRA):**  
  `"SELECT * FROM Users WHERE Email = '" + txtUsername.Text + "'"`  
  If a user types `' OR 1=1 --`, the SQL condition becomes always true!
- **Safe in NETRA (`UserRepository.GetByEmailOrName`, L13–21):**
```csharp
const string sql = @"
    SELECT TOP 1 u.*, r.RoleName
    FROM dbo.Users u
    INNER JOIN dbo.Roles r ON u.RoleID = r.RoleID
    WHERE u.Email = @Identifier OR u.FullName = @Identifier";
...
return conn.QueryFirstOrDefault<User>(sql, new { Identifier = identifier });
```
Because `@Identifier` is passed via a Dapper anonymous parameter object, SQL Server treats any `'`, `;`, or `--` strictly as literal text data—never as executable SQL syntax.

---

## 8. Transactions (`BeginTransaction`, `Commit`, `Rollback`)

In `BulkDataImport.aspx.cs` (lines 60–140), importing a CSV inserts multiple rows into `CrimeCases` or `Persons`:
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
1. `conn.BeginTransaction()` locks the batch inside one ACID unit.
2. `CreateCase(..., conn, tx)` passes both `existingConn` and `tx` to Dapper (`CaseRepository.cs` L110).
3. If a batch-level database error escapes, `tx.Rollback()` undoes every insert in the batch so partial corruption is impossible; otherwise `tx.Commit()` saves everything permanently. (Individual invalid CSV rows are caught cleanly inside the loop and counted as `failed`.)

---

## 9. How Data Travels UI → SQL Server → UI

```mermaid
flowchart LR
    UI["1. UI Control (.aspx) e.g., btnRegister / txtSearch"] --> CB["2. C# Code-Behind (.aspx.cs) reads inputs & validates"]
    CB --> Repo["3. Repository (DAL/Repositories/*.cs) prepares @Parameters"]
    Repo --> Dapper["4. Dapper executes T-SQL via DbConnectionFactory.CreateOpenConnection()"]
    Dapper --> SQL[("5. SQL Server (NetraDB) executes query & returns rows/SCOPE_IDENTITY")]
    SQL --> POCO["6. Dapper maps columns into C# POCO List<T> / Model"]
    POCO --> Bind["7. Code-Behind binds Repeater/GridView or serializes JSON for Chart.js/Leaflet"]
```
