# NETRA — Architecture, Design Patterns & Security Viva Guide

This guide covers **Part 4 (Architecture & Web Forms Lifecycle)** and **Part 6 (Security & Validation)** in clear, exam-ready English with exact file and line numbers.

---

## PART A — Architecture & Design Patterns

### 1. NETRA's 4-Layer View

| Layer | Folder / Files | Responsibility |
| :--- | :--- | :--- |
| **1. Presentation Layer** | `Site.Master`, `*.aspx`, `*.ashx` | Renders HTML/CSS/Bootstrap UI, Chart.js graphs, Leaflet maps, SVG link graph, and accepts clicks/AJAX inputs. |
| **2. Application & Security Logic** | `*.aspx.cs`, `*.ashx.cs`, `Security/` (`BaseAuthenticatedPage.cs`, `PasswordHasher.cs`, `AuditService.cs`) | Enforces authentication, RBAC, validation (`Page.IsValid`), LINQ analytics, EXIF parsing, CSV transaction control, and audit logging. |
| **3. Data Access Layer (DAL)** | `DAL/DbConnectionFactory.cs`, `DAL/Models/*.cs` (14), `DAL/Repositories/*.cs` (6) | Opens `SqlConnection` and executes parameterized Dapper T-SQL queries returning strongly-typed C# models. |
| **4. Database Layer** | SQL Server `NetraDB` (`NetraDB_Schema.sql`) | Stores all 14 normalized tables, constraints, and relations permanently. |

```mermaid
flowchart TD
    UI["1. Presentation Layer: .aspx Pages, Site.Master, JS Charts/Maps"] --> CB["2. Application & Security: .aspx.cs, .ashx.cs, BaseAuthenticatedPage, PasswordHasher, AuditService"]
    CB --> DAL["3. Data Access Layer: 6 Dapper Repositories + DbConnectionFactory + 14 Models"]
    DAL --> DB[("4. Database Layer: SQL Server NetraDB (14 Tables)")]
```

### 2. Design Patterns Used
1. **Repository Pattern (`DAL/Repositories/*.cs`):** Separates all SQL queries out of UI `.aspx.cs` files into domain-specific classes (`CaseRepository`, `PersonRepository`, `AlertRepository`, `UserRepository`, `AuditRepository`, `SettingsRepository`).
2. **Factory Pattern (`DAL/DbConnectionFactory.cs` L7–21):** Centralizes reading `Web.config`'s `"NetraDB"` connection string and opening `SqlConnection` in one place.
3. **Template Method / Lifecycle Hook (`Security/BaseAuthenticatedPage.cs` L22):** Overriding `OnInit` guarantees session & DB verification happens automatically before child `Page_Load` runs.

### 3. ASP.NET Web Forms Page Lifecycle (`OnInit`, `Page_Load`, `IsPostBack`, `ViewState`)

When a browser requests or submits a `.aspx` page, ASP.NET executes phases in this exact order:

```mermaid
sequenceDiagram
    participant Browser
    participant Base as BaseAuthenticatedPage (OnInit)
    participant Page as Concrete Page (Page_Load)
    participant Event as Control Event (e.g., btnFilter_Click)

    Browser->>Base: HTTP GET or POST (PostBack)
    Base->>Base: 1. OnInit: Verify Session & UserSessions DB row
    Note over Page: 2. LoadViewState restores dropdown/control values on PostBack
    Base->>Page: 3. Page_Load runs on EVERY request
    alt IsPostBack == false (First GET)
        Page->>Page: Populate dropdowns & initial data
    else IsPostBack == true (Button Click / Dropdown Change)
        Page->>Event: 4. Execute btn*_Click / ItemCommand / SelectedIndexChanged
    end
    Event-->>Browser: 5. Render HTML + hidden __VIEWSTATE -> Unload
```

- **`OnInit` (`BaseAuthenticatedPage.cs` L22):** Runs *first*, even before ViewState or `Page_Load`. Perfect for rejecting unauthenticated requests.
- **`ViewState`:** A hidden `<input name="__VIEWSTATE">` field automatically managed by Web Forms so controls like `hfSelectedCaseId` (`CrimeCases.aspx` L43) and `hfPersonId` (`PersonProfile.aspx` L30) remember their values across button clicks!
- **`IsPostBack`:** `false` on initial page load (typing URL), `true` when clicking an `<asp:Button>` or changing an `AutoPostBack="true"` dropdown. Checking `if (!IsPostBack)` in `Page_Load` prevents wiping user selections or overwriting edited text boxes on button click (e.g., `CrimeCases.aspx.cs` L12, `Settings.aspx.cs` L12).

### 4. Master Pages, Content Pages, Code-Behind & `Global.asax`
- **Master & Content Pages:** `Site.Master` holds the shared dark sidebar, topbar, unread alert count, and global search bar (`<asp:ContentPlaceHolder ID="MainContent">`, L335). Every page embeds only its unique UI inside `<asp:Content ContentPlaceHolderID="MainContent">`.
- **Code-Behind vs Designer:** `Page.aspx.cs` contains logic written by developers; `Page.aspx.designer.cs` stores control field declarations (`protected TextBox txtUsername;`) using C# `partial class`.
- **`Global.asax.cs` (L14–19):** Runs `Application_Start` once when IIS starts the website, registering:
  - **Routing (`App_Start/RouteConfig.cs`):** `routes.EnableFriendlyUrls(...)` so `/CrimeCases` works without `.aspx`.
  - **Bundling (`App_Start/BundleConfig.cs`):** Registers `WebFormsJs`, `MsAjaxJs`, `modernizr`, and jQuery script resource mappings.
- **HTTP Handlers (`.ashx`):** `GlobalSearchHandler.ashx.cs` & `AIAssistantHandler.ashx.cs` implement `IHttpHandler` + `IReadOnlySessionState` to return fast `application/json` directly via `context.Response.Write(JsonConvert.SerializeObject(...))` without ViewState overhead.

---

## PART B — Security & Validation

### 1. Authentication vs. Authorization
- **Authentication ("Who are you?"):** Verified in `Login.aspx.cs` (L27–41) by matching Email/FullName + verifying PBKDF2 password hash + creating a `UserSessions` row.
- **Authorization ("What are you allowed to do?"):** Verified in `BaseAuthenticatedPage.RequireRole(...)` (`Security/BaseAuthenticatedPage.cs` L42–55). For example, `UserManagement.aspx.cs` line 16 calls `RequireRole("Administrator", "Admin")`, blocking Analysts and Investigators.

### 2. Session Management (`Session` + `UserSessions` Table)
- On login (`Login.aspx.cs` L52–65), NETRA inserts a row into SQL `UserSessions`, saves `Session["UserId"]`, `Session["SessionId"]`, `Session["Role"]`, etc., and sets `HttpOnly` session cookies (`Web.config` L24).
- On **every request**, `BaseAuthenticatedPage.OnInit` calls `UserRepository.ValidateAndTouchSession(CurrentSessionId, CurrentUserId)` (`UserRepository.cs` L215–229) which only succeeds if **both** `UserSessions.IsActive = 1` **and** `Users.IsActive = 1`. Revoking a session in `SecuritySettings.aspx` or deactivating a user in `UserManagement.aspx` invalidates that browser immediately.

### 3. Password Hashing & PBKDF2 (`Security/PasswordHasher.cs`)
- Uses `Rfc2898DeriveBytes` (**PBKDF2-HMAC-SHA256**) with **16-byte CSPRNG random salt**, **100,000 iterations**, and **32-byte key** (`L9–31`), stored as `PBKDF2$SHA256$100000$<salt>$<hash>`.
- Uses constant-time XOR byte comparison (`FixedTimeEquals`, L97–108) to prevent timing attacks.
- Transparently upgrades legacy 64-char SHA-256 hashes on first successful login (`Login.aspx.cs` L43–48).

### 4. SQL Injection & XSS Defenses
- **SQL Injection Prevention:** 100% parameterized Dapper queries across all 6 repositories (`new { Identifier = identifier }`). Zero string concatenation for user inputs.
- **XSS Prevention:**
  - `Web.config` L24: `<httpCookies httpOnlyCookies="true" />` blocks JavaScript from reading cookies.
  - ASP.NET `<%: ... %>` syntax HTML-encodes output in `.aspx` and `Site.Master` (L9, L322, L328).
  - Client JavaScript calls `escapeHtml()` before building dropdown/SVG/map popup HTML (`Site.Master` L381, `NetworkAnalysis.aspx` L170, `CrimeMap.aspx`) and uses `.textContent` in `AIAssistant.aspx` (L67, L83).

### 5. Validation Controls & Client vs. Server Validation
- **Client-side validation** gives immediate feedback in the browser without a server trip; **Server-side validation** (`if (!Page.IsValid) return;` + C# checks) guarantees safety even if client JS is bypassed.
- **Actual ASP.NET Validation Controls Used in NETRA:**
  1. `asp:RequiredFieldValidator`: `Login.aspx` (L216, L230), `ForgotPassword.aspx` (L218), `RegisterCase.aspx` (L52, L59, L66, L96), `Settings.aspx` (L44, L50).
  2. `asp:RegularExpressionValidator`: Email regex validation in `ForgotPassword.aspx` (L220–222) and `Settings.aspx` (L51).
  3. `ValidationGroup`: Isolates form groups—e.g. `SettingsGroup` (`Settings.aspx` L44, L50, L66) and `RequestToken` (`ForgotPassword.aspx` L218, L220, L245)—plus `CausesValidation="false"` on Logout/Cancel/Filter buttons so clicking Logout isn't blocked by blank profile inputs.
- **Server-side checks beyond validators:** Password length `>= 6` (`SecuritySettings.aspx.cs` L41, `UserManagement.aspx.cs` L86), safe `int.TryParse`/`decimal.TryParse`, file extension whitelists + `Path.GetFileName` sanitization (`ImageInvestigation.aspx.cs` L40, `BulkDataImport.aspx.cs` L38).

### 6. Exception Handling, Audit Logging & Password Reset Workflow
- **Exception Handling:** `Web.config` L25 sets `<customErrors mode="RemoteOnly" />`. `AuditService.Log` swallows transient audit write errors (`Security/AuditService.cs` L16–19); `BulkDataImport` rolls back transactions on batch exceptions; `AIAssistantHandler` falls back to SQL briefings when the LLM API fails.
- **Audit Logging (`Security/AuditService.cs` + `AuditRepository.cs`):** Records `UserID` (nullable), `Action` (`USER_LOGIN`, `LOGIN_FAILED`, `CASE_CREATED`, `UNAUTHORIZED_ACCESS`, `PASSWORD_CHANGED`, etc.), `Module`, client `IPAddress` (from `HTTP_X_FORWARDED_FOR` or `UserHostAddress`), and `Details` into `AuditLogs`.
- **Password Reset (`ForgotPassword.aspx.cs`):**
  1. `btnReset_Click` verifies active user by email, generates an **18-byte CSPRNG hex token**, saves it via `SavePasswordResetToken` with **30-minute UTC expiry** (`DateTime.UtcNow.AddMinutes(30)`), and logs `PASSWORD_RESET_REQUESTED`.
  2. Sends email via `SmtpClient` (`TrySendResetEmail` L102–135) if `SmtpHost` is set; otherwise pre-fills `txtResetToken` locally for offline verification.
  3. `btnConfirmReset_Click` verifies email + token + `ResetTokenExpiry > GETUTCDATE()` (`UserRepository.GetByResetToken` L179–193), hashes new password with PBKDF2-SHA256, clears `ResetToken = NULL`, and logs `PASSWORD_RESET_COMPLETED`.
