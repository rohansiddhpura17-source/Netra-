# NETRA — Database Design & Data Access (`NetraDB`)

All schema definitions below come directly from `NetraDB_Schema.sql` (248 lines), and all queries come from `DAL/DbConnectionFactory.cs` and `DAL/Repositories/*.cs`.

---

## 1. Entity-Relationship Diagram (14 Tables)

```mermaid
erDiagram
    Roles ||--o{ Users : "assigns role to"
    Users ||--o{ UserSessions : "owns active/revoked"
    Users ||--|| UserPreferences : "configures UI & defaults"
    Users ||--|| NotificationPreferences : "configures alerts"
    Users ||--o{ CrimeCases : "assigned officer"
    Users ||--o{ CaseNotes : "authors"
    Users ||--o{ BulkDataImports : "uploads"
    Users ||--o{ AuditLogs : "triggers event"

    CaseStatuses ||--o{ CrimeCases : "classifies status"
    CrimeCases ||--o{ CaseNotes : "contains notes"
    CrimeCases ||--o{ CasePersons : "involves"
    Persons ||--o{ CasePersons : "linked to"
    Persons ||--o{ PersonRelationships : "Person1ID"
    Persons ||--o{ PersonRelationships : "Person2ID"

    Alerts {
        int AlertID PK
        nvarchar Title
        nvarchar Message
        nvarchar Sector
        nvarchar Severity
        bit IsRead
        datetime CreatedAt
    }

    Roles {
        int RoleID PK
        nvarchar RoleName UK
        nvarchar Description
        datetime CreatedAt
    }

    Users {
        int UserID PK
        nvarchar FullName
        nvarchar Email UK
        nvarchar PasswordHash
        int RoleID FK
        nvarchar Department
        nvarchar ProfilePicturePath
        bit IsActive
        bit TwoFactorEnabled
        nvarchar TwoFactorMethod
        datetime LastPasswordChangeDate
        nvarchar ResetToken
        datetime ResetTokenExpiry
        datetime CreatedAt
    }

    UserSessions {
        int SessionID PK
        int UserID FK
        nvarchar DeviceName
        nvarchar Location
        nvarchar IPAddress
        datetime LastActive
        bit IsCurrentSession
        bit IsActive
    }

    CaseStatuses {
        int StatusID PK
        nvarchar StatusName UK
    }

    CrimeCases {
        int CaseID PK
        nvarchar CaseNumber UK
        nvarchar Title
        nvarchar Description
        nvarchar CrimeType
        nvarchar Severity
        int StatusID FK
        nvarchar District
        nvarchar LocationSector
        decimal Latitude
        decimal Longitude
        datetime IncidentDate
        int AssignedOfficerID FK
        datetime CreatedAt
        datetime UpdatedAt
    }

    CaseNotes {
        int NoteID PK
        int CaseID FK
        int UserID FK
        nvarchar NoteText
        datetime CreatedAt
    }

    Persons {
        int PersonID PK
        nvarchar FullName
        nvarchar Alias
        nvarchar NationalID
        nvarchar Gender
        date DateOfBirth
        nvarchar RiskLevel
        nvarchar PhotoPath
        nvarchar LastKnownLocation
        nvarchar Notes
        datetime CreatedAt
    }

    CasePersons {
        int CasePersonID PK
        int CaseID FK
        int PersonID FK
        nvarchar RoleInCase
        datetime AddedAt
    }

    PersonRelationships {
        int RelationshipID PK
        int Person1ID FK
        int Person2ID FK
        nvarchar RelationshipType
        decimal StrengthScore
        nvarchar Notes
        datetime CreatedAt
    }

    BulkDataImports {
        int ImportID PK
        nvarchar FileName
        nvarchar FileType
        int TotalRecords
        int SuccessfulRecords
        int FailedRecords
        nvarchar Status
        int UploadedBy FK
        datetime UploadedAt
    }

    AuditLogs {
        int LogID PK
        int UserID FK
        nvarchar Action
        nvarchar Module
        nvarchar IPAddress
        nvarchar Details
        datetime Timestamp
    }

    UserPreferences {
        int UserPrefID PK
        int UserID FK
        nvarchar AppTheme
        nvarchar AccentColor
        nvarchar DisplayDensity
        bit KeepSidebarExpanded
        bit ShowStatusBadges
        bit ShowTimestamps
        nvarchar DefaultDistrict
        nvarchar DefaultDateRange
        nvarchar DefaultCrimeType
        nvarchar DefaultSeverity
        nvarchar Language
        nvarchar TimeZone
        nvarchar DateFormat
        nvarchar TimeFormat
    }

    NotificationPreferences {
        int PreferenceID PK
        int UserID FK
        bit HighRiskAreaAlerts
        bit UnusualActivityAlerts
        bit PatternDetectedAlerts
        bit CaseAssignedAlerts
        bit InAppChannel
        bit EmailChannel
        bit DesktopChannel
        nvarchar EmailFrequency
    }
```

---

## 2. Table Breakdown (All 14 Tables)

### A. User Management & Authentication
1. **`Roles`** (`NetraDB_Schema.sql` L35–40): Lookup table (`Administrator`, `Intelligence Analyst`, `Investigating Officer`). `RoleName` has a `UNIQUE` constraint.
2. **`Users`** (L42–57): Stores credentials (`PasswordHash` up to `NVARCHAR(256)` for `PBKDF2$SHA256$...`), FK `RoleID`, `IsActive` soft-disable flag, 2FA settings (`TwoFactorEnabled`, `TwoFactorMethod`), and password recovery columns (`ResetToken`, `ResetTokenExpiry`). `Email` is `UNIQUE`.
3. **`UserSessions`** (L59–68): Tracks server-verified login sessions (`SessionID`, `UserID`, `DeviceName`, `IPAddress`, `LastActive`, `IsCurrentSession`, `IsActive`). Revoking rows here immediately invalidates browser sessions on next request.

### B. Crime Cases & Investigations
4. **`CaseStatuses`** (L74–77): Normalized lookup table (`Active Investigation`, `Under Review`, `Closed`, `Pending Ingestion`).
5. **`CrimeCases`** (L79–95): Central case entity with `UNIQUE` `CaseNumber`, `CrimeType`, `Severity`, FK `StatusID`, geographic coordinates (`Latitude DECIMAL(9,6)`, `Longitude DECIMAL(9,6)`), `IncidentDate`, and nullable FK `AssignedOfficerID -> Users(UserID)`.
6. **`CaseNotes`** (L97–103): Investigation timeline notes, evidence upload logs, and EXIF forensic summaries linked to `CrimeCases(CaseID)` and author `Users(UserID)`.

### C. Persons & Link Network
7. **`Persons`** (L109–121): Individuals of interest (`FullName`, `Alias`, `NationalID`, `Gender`, `DateOfBirth`, `RiskLevel`, `PhotoPath`, `LastKnownLocation`, `Notes`).
8. **`CasePersons`** (L123–129): Many-to-many junction table connecting `CrimeCases` and `Persons` with a `RoleInCase` attribute (`Suspect`, `Victim`, etc.). Duplicate `(CaseID, PersonID)` inserts are prevented in SQL (`PersonRepository.cs` L104).
9. **`PersonRelationships`** (L131–139): Directed/undirected graph edges linking two rows in `Persons` (`Person1ID` and `Person2ID`), `RelationshipType`, and `StrengthScore DECIMAL(3,2)`.

### D. Alerts, Preferences & Operations
10. **`Alerts`** (L145–153): Standalone operational alerts (`Title`, `Message`, `Sector`, `Severity`, `IsRead`, `CreatedAt`). Note: `Alerts` does not hold a foreign key to `CrimeCases`; related alerts reference case numbers in `Title`/`Message`.
11. **`NotificationPreferences`** (L155–166): Per-user toggles for alert categories (`HighRiskAreaAlerts`, etc.), delivery channels (`InAppChannel`, `EmailChannel`, `DesktopChannel`), and `EmailFrequency`.
12. **`UserPreferences`** (L172–189): `UNIQUE` on `UserID` (enforcing a **1-to-1** relationship with `Users`). Stores UI appearance (`AppTheme`, `AccentColor`, `DisplayDensity`) and default analytical filters (`DefaultDistrict`, `Language`, `TimeZone`).
13. **`BulkDataImports`** (L195–205): Tracks CSV batch import outcomes (`TotalRecords`, `SuccessfulRecords`, `FailedRecords`, `Status`, `UploadedBy`).
14. **`AuditLogs`** (L207–215): Immutable security & activity trail (`UserID` nullable for anonymous failed logins, `Action`, `Module`, `IPAddress`, `Details`, `Timestamp`).

---

## 3. Data Access Patterns with Dapper

1. **Connection Management (`DAL/DbConnectionFactory.cs` L7–21):** Every repository opens a scoped `SqlConnection` inside `using (var conn = DbConnectionFactory.CreateOpenConnection())` so connections always return to the ADO.NET pool immediately.
2. **Parameterized Queries Everywhere:** All user inputs (`@Search`, `@Email`, `@Severity`, `@Offset`) are bound as Dapper anonymous object parameters, completely preventing SQL Injection.
3. **Optional Filters via T-SQL `IS NULL` Pattern (`CaseRepository.cs` L27–33):**  
   `WHERE (@Search IS NULL OR c.CaseNumber LIKE @SearchLike ...)` allows one compiled query to support any combination of optional UI filters.
4. **Server-Side Pagination (`AuditRepository.cs` L44–50):**  
   Uses SQL Server `OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY` alongside a `COUNT(*)` query instead of loading thousands of log rows into memory.
5. **Explicit ADO.NET Transactions (`BulkDataImport.aspx.cs` L60–140):**  
   Shares one `conn` and `IDbTransaction tx = conn.BeginTransaction()` across `CaseRepository.CreateCase(..., conn, tx)` and `PersonRepository.CreatePerson(..., conn, tx)` so multi-row CSV imports commit atomically or roll back on batch failure.
6. **Idempotent Upserts (`SettingsRepository.cs` L33–52):**  
   Uses `IF EXISTS (...) UPDATE ... ELSE INSERT ...` and auto-provisioning on `GetUserPreferences` / `GetNotificationPreferences` so settings never crash with null references.
