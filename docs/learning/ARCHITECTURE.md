# NETRA — Software Architecture

## 1. Architectural Style

NETRA follows a **3-Layer N-Tier Web Forms Architecture** inside a single ASP.NET Web Application project (`Netra.csproj`), keeping UI rendering, security/cross-cutting concerns, and database access clearly separated by folder and namespace:

1. **Presentation Layer (`*.aspx`, `Site.Master`, `*.ashx`):**  
   Handles HTML/CSS/JS rendering, ASP.NET server controls, input validators, and code-behind event handlers (`Page_Load`, `btn*_Click`, `ItemCommand`).
2. **Security & Cross-Cutting Layer (`Netra.Security` — `Security/`):**  
   Centralizes authentication checks, SQL Server session validation, RBAC role enforcement (`BaseAuthenticatedPage`), password hashing (`PasswordHasher`), and audit logging (`AuditService`).
3. **Data Access Layer (`Netra.DAL` — `DAL/`):**  
   Splits into **Connection Management** (`DbConnectionFactory`), **Domain Models / POCOs** (`DAL/Models/*.cs`), and **Repositories** (`DAL/Repositories/*.cs`) executing parameterized T-SQL queries with Dapper against `NetraDB`.

---

## 2. Architecture Block Diagram

```mermaid
flowchart LR
    subgraph Client["Browser Client"]
        Pages["Web Forms UI (.aspx)"]
        Charts["Chart.js / Leaflet / SVG"]
        Ajax["fetch() JSON Calls"]
    end

    subgraph Presentation["NETRA Presentation (Netra namespace)"]
        Master["Site.Master / Site.cs"]
        CodeBehind["24 Page Code-Behinds (*.aspx.cs)"]
        Handlers["AIAssistantHandler.ashx / GlobalSearchHandler.ashx"]
        Config["Global.asax / RouteConfig / BundleConfig"]
    end

    subgraph Security["Security Layer (Netra.Security)"]
        BasePage["BaseAuthenticatedPage"]
        Hasher["PasswordHasher (PBKDF2)"]
        Audit["AuditService"]
    end

    subgraph DAL["Data Access Layer (Netra.DAL)"]
        Factory["DbConnectionFactory"]
        CaseRepo["CaseRepository"]
        PersonRepo["PersonRepository"]
        AlertRepo["AlertRepository"]
        UserRepo["UserRepository"]
        AuditRepo["AuditRepository"]
        SettingsRepo["SettingsRepository"]
    end

    DB[("SQL Server: NetraDB")]

    Pages --> Master
    Master --> CodeBehind
    Charts --> CodeBehind
    Ajax --> Handlers
    CodeBehind -->|Inherits| BasePage
    BasePage --> UserRepo
    BasePage --> Audit
    CodeBehind --> Hasher
    CodeBehind --> CaseRepo & PersonRepo & AlertRepo & UserRepo & AuditRepo & SettingsRepo
    Handlers --> CaseRepo & PersonRepo & AlertRepo
    Audit --> AuditRepo
    CaseRepo & PersonRepo & AlertRepo & UserRepo & AuditRepo & SettingsRepo --> Factory --> DB
```

---

## 3. Authenticated Page Request Lifecycle

Every protected `.aspx` page inherits `Netra.Security.BaseAuthenticatedPage` instead of `System.Web.UI.Page`. Because `BaseAuthenticatedPage` overrides `OnInit(EventArgs e)`, security verification happens **before** `Page_Load` or any button click event runs.

```mermaid
sequenceDiagram
    participant Browser
    participant IIS as ASP.NET Pipeline
    participant Base as BaseAuthenticatedPage.OnInit
    participant UserRepo as UserRepository
    participant Page as Concrete Page (e.g., CrimeCases.aspx.cs)
    participant DB as NetraDB (SQL Server)

    Browser->>IIS: GET /CrimeCases.aspx (Session Cookie)
    IIS->>Base: Trigger Page Init (OnInit)
    alt Session missing UserId or SessionId
        Base-->>Browser: 302 Redirect -> ~/Login.aspx
    else Session keys present
        Base->>UserRepo: ValidateAndTouchSession(SessionId, UserId)
        UserRepo->>DB: UPDATE UserSessions SET LastActive=GETDATE() WHERE IsActive=1 AND User.IsActive=1
        DB-->>UserRepo: @@ROWCOUNT
        alt RowCount == 0 (Revoked or Deactivated)
            Base->>Base: Session.Clear() & Session.Abandon()
            Base-->>Browser: 302 Redirect -> ~/Login.aspx
        else Valid Active Session
            Base->>Page: Proceed to base.OnInit(e) -> Page_Load
            opt Admin-Only Page (e.g., UserManagement)
                Page->>Base: RequireRole("Administrator", "Admin")
            end
            Page->>DB: Query domain data via Dapper Repository
            DB-->>Page: Strongly-typed POCOs
            Page-->>Browser: Rendered HTML with Master Page
        end
    end
```

---

## 4. Asynchronous JSON Handler Lifecycle (`.ashx`)

Two interactive features (`GlobalSearchHandler.ashx` in the top bar and `AIAssistantHandler.ashx` on `AIAssistant.aspx`) use lightweight `IHttpHandler` endpoints instead of full Web Forms ViewState PostBacks.

```mermaid
sequenceDiagram
    participant JS as Browser fetch()
    participant Handler as AIAssistantHandler.ashx (IHttpHandler)
    participant Repos as Case/Person/Alert Repositories
    participant Audit as AuditService
    participant LLM as External OpenAI API (Optional)

    JS->>Handler: POST /AIAssistantHandler.ashx {"prompt": "..."}
    Handler->>Handler: Check Session["UserId"] != null (401 if null)
    Handler->>Repos: Fetch KPIs, top/matching cases, matching persons, unread alerts
    Repos-->>Handler: Live SQL Server snapshot
    alt AIAssistantApiKey configured in Web.config
        Handler->>LLM: POST Chat Completions (Bearer token + NetraDB context)
        alt LLM succeeds
            LLM-->>Handler: JSON choices[0].message.content
        else LLM throws or times out (25s)
            Handler->>Handler: BuildFallbackBriefing() from live DB context
        end
    else No API key configured
        Handler->>Handler: BuildFallbackBriefing() from live DB context
    end
    Handler->>Audit: Log AI_ASSISTANT_QUERY
    Handler-->>JS: 200 application/json {"reply": "...", "mode": "..."}
```

---

## 5. Folder & File Organization

| Path | Responsibility |
| :--- | :--- |
| `Global.asax.cs`, `App_Start/` | Application startup hooks: registers `FriendlyUrls` (`RouteConfig`) and script bundles (`BundleConfig`). |
| `Site.Master`, `Site.Master.cs` | Shared dark navigation shell: active route highlighting, unread alert badge, top global search bar (`fetch`), user initials avatar. |
| `Security/` | `BaseAuthenticatedPage.cs`, `PasswordHasher.cs`, `AuditService.cs`. |
| `DAL/DbConnectionFactory.cs` | Opens `SqlConnection` using `"NetraDB"` connection string from `Web.config`. |
| `DAL/Models/` | 14 C# entity/view-projection classes matching the SQL tables and join aliases. |
| `DAL/Repositories/` | 6 Dapper repository classes encapsulating all SQL commands. |
| `*.aspx`, `*.aspx.cs`, `*.aspx.designer.cs` | 24 Web Forms pages implementing all UI modules and event handlers. |
| `*.ashx`, `*.ashx.cs` | 2 HTTP handlers returning JSON for global live search and AI assistant queries. |
| `NetraDB_Schema.sql` | Complete SQL Server DDL and baseline seed data script (14 tables). |
| `App_Data/Uploads/` | Local file storage folder for uploaded case evidence and forensic investigation images. |
| `Images/`, `Content/`, `Scripts/` | Profile/demo JPEGs, Bootstrap CSS, jQuery, Modernizr, and ASP.NET AJAX scripts. |

---

## 6. Design Trade-offs in This Architecture

- **Why Web Forms + Dapper?** Rapid server-control binding (`Repeater`, `GridView`, `DropDownList`, `RequiredFieldValidator`) combined with explicit, fast SQL control through Dapper (`DbConnectionFactory`).
- **Why Manual Instantiation instead of a DI Container?** Classic `.NET Framework 4.8.1` Web Forms instantiates pages via ASP.NET's default parameterless page handler factory (`new CrimeCases()`), so repositories are instantiated inside methods (`new CaseRepository()`). While simple and dependency-free, this couples pages directly to concrete repositories (making unit testing without a database harder).
