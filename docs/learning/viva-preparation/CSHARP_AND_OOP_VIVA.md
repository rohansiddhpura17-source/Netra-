# NETRA — C# and OOP Viva Guide (100% Source-Verified)

This guide covers every C# and Object-Oriented Programming concept examiners ask—with **complete honesty**. Where NETRA directly implements a concept, the exact file, line number, and real code snippet are shown. Where NETRA uses a framework mechanism or **does not** implement a keyword (such as `sealed`, `abstract` custom classes, or custom `delegate` declarations), this guide tells you clearly so you never accidentally bluff in front of your examiner.

---

## Quick Verification Map

| # | Concept | Actually Used in NETRA? | Primary Location(s) |
| :--- | :--- | :--- | :--- |
| 1 | Class & Object | **YES** | `DAL/Models/*.cs`, `DAL/Repositories/*.cs` |
| 2 | Encapsulation | **YES** | `Default.aspx.cs` L11–23, `Security/PasswordHasher.cs` L97 |
| 3 | Inheritance | **YES** | `Security/BaseAuthenticatedPage.cs` L8, 22 `.aspx.cs` pages |
| 4 | Abstraction | **YES** (Repository + Interfaces) | `DAL/Repositories/*.cs`, `IHttpHandler`, `IDbConnection` |
| 5 | Polymorphism | **YES** (Runtime method overriding + Interface dispatch) | `BaseAuthenticatedPage.OnInit`, `IHttpHandler.ProcessRequest` |
| 6 | Method Overloading | **NO custom overloads** (Uses optional params + BCL overloads) | Optional params in `CaseRepository.CreateCase` L83 |
| 7 | Method Overriding | **YES** | `Security/BaseAuthenticatedPage.cs` L22 (`override OnInit`) |
| 8 | Constructors | **Default implicit + BCL parameterized calls** | `DbConnectionFactory.cs` L17 (`new SqlConnection(...)`) |
| 9 | Access Modifiers | **YES** (`public`, `protected`, `private`) | `BaseAuthenticatedPage.cs` L10–57, `PasswordHasher.cs` L97 |
| 10 | Abstract Classes | **NO custom abstract class** (Framework `TemplateControl` only) | `BaseAuthenticatedPage` is concrete (`public class`) |
| 11 | Interfaces | **Implements/Consumes BCL interfaces** (No custom `interface`) | `GlobalSearchHandler.ashx.cs` L10, `BulkDataImport.aspx.cs` L61 |
| 12 | Delegates | **Framework EventHandlers & LINQ Lambdas only** (No custom `delegate`) | `Login.aspx` L244 (`OnClick`), `Analytics.aspx.cs` L81 |
| 13 | Events & Event Handlers | **YES** (Web Forms events; no custom `event` keyword) | `Page_Load`, `btnSignIn_Click`, `rptCases_ItemCommand` |
| 14 | `static` Keyword | **YES** | `DbConnectionFactory.cs` L7, `PasswordHasher.cs` L7, `AuditService.cs` L6 |
| 15 | Partial Classes | **YES** | All `.aspx.cs` + `.aspx.designer.cs`, `Site.Master.cs` |
| 16 | Properties | **YES** (Auto, `private set`, expression-bodied `=>`) | `DAL/Models/*.cs`, `Default.aspx.cs` L11–23, `BaseAuthenticatedPage.cs` L10–20 |
| 17 | Collections | **YES** | `List<T>`, `Dictionary<string, int>`, `HashSet<int>`, `KeyValuePair<string, int>` |
| 18 | Generics | **YES** | `List<CrimeCase>`, `conn.Query<T>()`, `ExecuteScalar<int>()`, `int?` |
| 19 | LINQ | **YES** | `Analytics.aspx.cs` L81–118, `RiskAnalysis.aspx.cs` L35–55, `NetworkAnalysis.aspx.cs` |
| 20 | Exception Handling | **YES** | `BulkDataImport.aspx.cs` L63–139, `AIAssistantHandler.ashx.cs` L80–108, `AuditService.cs` L10–19 |
| 21 | `sealed` Keyword | **NOT USED** in NETRA | Explain concept + say honestly it isn't applied |
| 22 | `using` Statement & `IDisposable` | **`using` YES; custom `IDisposable` NO** | `BulkDataImport.aspx.cs` L60–61, `PasswordHasher.cs` L20, `ImageInvestigation.aspx.cs` L66–67 |

---

## Detailed Walkthrough of All 22 Concepts

### 1. Class and Object
1. **Definition:** A **class** is a blueprint describing data (properties) and behavior (methods); an **object** is a live instance created in memory with `new`.
2. **Used in NETRA?** **YES.**
3. **File & Line:** `DAL/Models/CrimeCase.cs` (L5–23) and `RegisterCase.aspx.cs` (L69, L107).
4. **Actual Code (`RegisterCase.aspx.cs`, L69, L107–113):**
```csharp
var caseRepo = new CaseRepository();
...
var model = new CrimeCase
{
    CaseNumber = caseNum,
    Title = txtTitle.Text.Trim(),
    CrimeType = ddlCrimeType.SelectedValue,
    Severity = ddlSeverity.SelectedValue
};
```
5. **Line-by-Line:** `new CaseRepository()` creates a repository object to access SQL; `new CrimeCase { ... }` creates a `CrimeCase` object and fills its fields before saving.
6. **Why used:** Groups related fields (like a crime case's number, title, severity, coordinates) into one strongly-typed unit.
7. **Examiner Answer:** *"Every table in `NetraDB` has a corresponding model class in `DAL/Models/`, and code-behind pages instantiate repository objects like `new CaseRepository()` to perform CRUD operations."*

---

### 2. Encapsulation
1. **Definition:** Bundling data and methods together while restricting direct modification using `private` helpers and read-only setters (`private set`).
2. **Used in NETRA?** **YES.**
3. **File & Line:** `Default.aspx.cs` (L11–23) and `Security/PasswordHasher.cs` (L9–12, L97).
4. **Actual Code (`Default.aspx.cs`, L11–18):**
```csharp
public int TotalCases { get; private set; }
public int OpenCases { get; private set; }
public int ClosedCases { get; private set; }
```
5. **Line-by-Line:** `Default.aspx` markup can *read* `TotalCases` via `<%: TotalCases %>`, but external classes cannot overwrite `TotalCases` because `set` is `private`. Similarly, `PasswordHasher` keeps `SaltSize`, `Iterations`, and `FixedTimeEquals` `private` inside the class.
6. **Why used:** Protects internal state and cryptographic constants from accidental corruption.
7. **Examiner Answer:** *"We used `private set` properties on pages like `Default.aspx.cs` and `private` helper methods/constants inside `PasswordHasher.cs` so callers only use safe public APIs."*

---

### 3. Inheritance
1. **Definition:** A child class derives properties and methods from a parent class using `: ParentClass`, promoting code reuse.
2. **Used in NETRA?** **YES — core security backbone!**
3. **File & Line:** `Security/BaseAuthenticatedPage.cs` (L8), `Default.aspx.cs` (L9), `CrimeCases.aspx.cs` (L8), `UserManagement.aspx.cs` (L10).
4. **Actual Code (`Security/BaseAuthenticatedPage.cs` L8 & `CrimeCases.aspx.cs` L8):**
```csharp
public class BaseAuthenticatedPage : Page
...
public partial class CrimeCases : BaseAuthenticatedPage
```
5. **Line-by-Line:** `BaseAuthenticatedPage` inherits `System.Web.UI.Page`. Every secured page (`CrimeCases`, `UserManagement`, `Default`, etc.) inherits `BaseAuthenticatedPage` instead of `Page`, automatically receiving `CurrentUserId`, `IsAdmin`, `RequireRole()`, and session protection.
6. **Why used:** Eliminates duplicating authentication checks across 22 different `.aspx.cs` pages.
7. **Examiner Answer:** *"I can show you right in `Security/BaseAuthenticatedPage.cs` line 8: `BaseAuthenticatedPage` inherits `Page`, and all 22 protected pages inherit `BaseAuthenticatedPage` so session validation and `RequireRole` are shared automatically."*

---

### 4. Abstraction
1. **Definition:** Hiding complex low-level implementation details behind a simple high-level API.
2. **Used in NETRA?** **YES.**
3. **File & Line:** `DAL/Repositories/CaseRepository.cs` (L20–51), `Security/AuditService.cs` (L8–20), `DAL/DbConnectionFactory.cs` (L9–20).
4. **Actual Code (`Security/AuditService.cs`, L8–15):**
```csharp
public static void Log(int? userId, string action, string module, string details, HttpRequest request = null)
{
    try
    {
        string ip = GetClientIp(request ?? HttpContext.Current?.Request);
        var repo = new AuditRepository();
        repo.InsertLog(userId, action, module, ip, details);
```
5. **Line-by-Line:** Pages simply call `AuditService.Log(CurrentUserId, "CASE_CREATED", ...)`. They do not know about `HTTP_X_FORWARDED_FOR` IP parsing, `SqlConnection`, Dapper, or `AuditLogs` SQL columns.
6. **Why used:** Keeps UI pages clean, readable, and shielded from database/IP plumbing.
7. **Examiner Answer:** *"Every SQL query and connection detail is abstracted inside `DAL/Repositories/` and `AuditService.Log()`, so pages call simple semantic methods like `caseRepo.GetDashboardKpis()`."*

---

### 5. Polymorphism
1. **Definition:** "Many forms"—calling the same method/interface contract (`OnInit` or `ProcessRequest`) produces specialized behavior depending on the runtime object type.
2. **Used in NETRA?** **YES (via Method Overriding in `Page` lifecycle + Interface dispatch in `IHttpHandler`).**
3. **File & Line:** `Security/BaseAuthenticatedPage.cs` (L22), `GlobalSearchHandler.ashx.cs` (L10–12), `AIAssistantHandler.ashx.cs` (L17–26).
4. **Actual Code (`Security/BaseAuthenticatedPage.cs`, L22 & `GlobalSearchHandler.ashx.cs`, L12):**
```csharp
protected override void OnInit(EventArgs e) // Polymorphic hook called by ASP.NET Page pipeline
...
public class GlobalSearchHandler : IHttpHandler, IReadOnlySessionState
{
    public void ProcessRequest(HttpContext context) { ... }
}
```
5. **Line-by-Line:** ASP.NET treats every `.aspx` page polymorphically as a `Page` and invokes `OnInit()`; because `BaseAuthenticatedPage` overrides `OnInit`, our security check runs dynamically before child logic. Likewise, IIS invokes `IHttpHandler.ProcessRequest(context)` polymorphically on both `GlobalSearchHandler` and `AIAssistantHandler`.
6. **Why used:** Allows ASP.NET and IIS pipelines to run our custom security and JSON logic cleanly through standard base contracts.
7. **Examiner Answer:** *"We use runtime polymorphism in two places: overriding `Page.OnInit` in `BaseAuthenticatedPage`, and implementing `IHttpHandler.ProcessRequest` differently in `GlobalSearchHandler` and `AIAssistantHandler`."*

---

### 6. Method Overloading
1. **Definition:** Defining multiple methods with the same name in the same class having different parameter lists.
2. **Used in NETRA?** **NO custom overloaded methods declared.** Instead, NETRA uses **optional parameters** (`= null`) and calls overloaded BCL methods (`HttpUtility.UrlEncode`, `Response.Redirect`).
3. **File & Line:** `DAL/Repositories/CaseRepository.cs` (L20, L83), `Security/AuditService.cs` (L8), `Login.aspx.cs` (L69).
4. **Actual Code (`DAL/Repositories/CaseRepository.cs`, L83):**
```csharp
public int CreateCase(CrimeCase crimeCase, IDbConnection existingConn = null, IDbTransaction tx = null)
```
5. **Line-by-Line:** Instead of writing two overloads `CreateCase(CrimeCase)` and `CreateCase(CrimeCase, IDbConnection, IDbTransaction)`, one method uses default `= null` parameters so `RegisterCase` passes 1 argument while `BulkDataImport` passes 3 arguments.
6. **Why used:** Keeps repository APIs concise without duplicating method signatures.
7. **Examiner Answer:** *"Honestly, we didn't declare separate custom method overloads in NETRA—we achieved the same flexibility using optional default parameters like `CreateCase(crimeCase, existingConn = null, tx = null)` and calling overloaded .NET methods like `Response.Redirect(url, false)`."*

---

### 7. Method Overriding
1. **Definition:** A derived class replaces or extends a `virtual` or `abstract` method defined in its parent class using `override`.
2. **Used in NETRA?** **YES.**
3. **File & Line:** `Security/BaseAuthenticatedPage.cs` (L22–40).
4. **Actual Code (`Security/BaseAuthenticatedPage.cs`, L22, L39):**
```csharp
protected override void OnInit(EventArgs e)
{
    ...
    base.OnInit(e);
}
```
5. **Line-by-Line:** `Page.OnInit` is `virtual` in ASP.NET. `BaseAuthenticatedPage` overrides it to run session verification *first*, then calls `base.OnInit(e)` only if the session is valid.
6. **Why used:** Intercepts the ASP.NET page lifecycle globally before any child control or `Page_Load` runs.
7. **Examiner Answer:** *"In `Security/BaseAuthenticatedPage.cs` line 22, we `override OnInit(EventArgs e)` so ASP.NET checks `Session` and `UserSessions` before any protected page loads."*

---

### 8. Constructors
1. **Definition:** Special methods matching the class name that run automatically when `new ClassName(...)` allocates an object.
2. **Used in NETRA?** Custom NETRA models/repositories rely on **C#'s implicit parameterless constructor + object initializers** (`new CrimeCase { ... }`), while calling **parameterized BCL constructors** (`new SqlConnection(...)`, `new Rfc2898DeriveBytes(...)`, `new SmtpClient(...)`, `new ListItem(...)`).
3. **File & Line:** `DAL/DbConnectionFactory.cs` (L17), `Security/PasswordHasher.cs` (L26), `RegisterCase.aspx.cs` (L42, L107).
4. **Actual Code (`Security/PasswordHasher.cs`, L26):**
```csharp
using (var pbkdf2 = new Rfc2898DeriveBytes(password, salt, Iterations, HashAlgorithmName.SHA256))
```
5. **Line-by-Line:** `Rfc2898DeriveBytes`'s parameterized constructor initializes the password, 16-byte salt, 100,000 iterations, and SHA-256 algorithm in one step. Meanwhile, `new CrimeCase { Title = ... }` calls the implicit parameterless constructor followed by property setters.
6. **Why used:** Ensures required dependencies (connection string, cryptographic salt/iterations) are supplied immediately when framework objects are constructed.
7. **Examiner Answer:** *"Our POCO models and repositories use default parameterless constructors with C# object initializers, and we invoke parameterized framework constructors like `new SqlConnection(...)` and `new Rfc2898DeriveBytes(...)`."*

---

### 9. Access Modifiers (`public`, `protected`, `private`)
1. **Definition:** Keywords controlling visibility (`public`: anywhere; `protected`: inside class & subclasses; `private`: only inside the declaring class). *(Note: `internal` is not used in NETRA.)*
2. **Used in NETRA?** **YES.**
3. **File & Line:** `Security/BaseAuthenticatedPage.cs` (L8, L10, L42, L57), `Security/PasswordHasher.cs` (L9–14, L97), `Default.aspx.cs` (L11).
4. **Actual Code (`Security/BaseAuthenticatedPage.cs`, L10, L42, L57):**
```csharp
public class BaseAuthenticatedPage : Page
{
    protected int CurrentUserId => ...
    protected void RequireRole(params string[] allowedRoles) { ... }
    private void RedirectToLogin() { Response.Redirect("~/Login.aspx", true); }
}
```
5. **Line-by-Line:** `BaseAuthenticatedPage` is `public` so pages can inherit it; `CurrentUserId` and `RequireRole` are `protected` so child pages like `UserManagement` can call them without exposing them publicly; `RedirectToLogin` is `private` because only `BaseAuthenticatedPage` needs it.
6. **Why used:** Enforces least privilege inside C# code.
7. **Examiner Answer:** *"We use `public` for repository/page contracts, `protected` in `BaseAuthenticatedPage` for inherited helpers like `CurrentUserId` and `RequireRole`, and `private` for internal helpers like `FixedTimeEquals`."*

---

### 10. Abstract Classes
1. **Definition:** A class marked `abstract` that cannot be instantiated directly and is meant purely as a base class (often containing abstract methods without bodies).
2. **Used in NETRA?** **NO custom `abstract class` is declared in NETRA.** `BaseAuthenticatedPage` is a regular concrete class (`public class BaseAuthenticatedPage : Page`), though `System.Web.UI.Page` itself inherits from .NET's `abstract class TemplateControl`.
3. **File & Line:** N/A (see `Security/BaseAuthenticatedPage.cs` L8).
4. **Code Example (How NETRA actually did it vs `abstract`):**
```csharp
// Actual code in Security/BaseAuthenticatedPage.cs (L8):
public class BaseAuthenticatedPage : Page
// Could optionally be marked 'public abstract class BaseAuthenticatedPage : Page' since it's only inherited!
```
5. **Explanation:** The team created `BaseAuthenticatedPage` as a normal `public class` so inheritance works immediately with Web Forms code-behinds.
6. **Why (conceptual):** Marking it `abstract` prevents anyone from calling `new BaseAuthenticatedPage()` directly, though Web Forms pages are instantiated by ASP.NET routing anyway.
7. **Examiner Answer:** *"Honestly, we didn't declare a custom `abstract` keyword on `BaseAuthenticatedPage` (`Security/BaseAuthenticatedPage.cs` L8 uses `public class`), though structurally it acts as our shared base class inheriting `Page`."*

---

### 11. Interfaces
1. **Definition:** A pure contract declaring method/property signatures with no implementation body; a class implementing an interface *must* provide every member.
2. **Used in NETRA?** **YES — NETRA implements and consumes .NET interfaces** (`IHttpHandler`, `IReadOnlySessionState`, `IDbConnection`, `IDbTransaction`), though **no custom `interface` (like `ICaseRepository`) is declared**.
3. **File & Line:** `GlobalSearchHandler.ashx.cs` (L10), `AIAssistantHandler.ashx.cs` (L17), `DAL/Repositories/CaseRepository.cs` (L83).
4. **Actual Code (`GlobalSearchHandler.ashx.cs`, L10–12, L55):**
```csharp
public class GlobalSearchHandler : IHttpHandler, IReadOnlySessionState
{
    public void ProcessRequest(HttpContext context) { ... }
    ...
    public bool IsReusable => false;
}
```
5. **Line-by-Line:** Implementing `IHttpHandler` requires providing `ProcessRequest(HttpContext)` and `IsReusable`. Adding marker interface `IReadOnlySessionState` signals IIS to load `context.Session` in read-only mode.
6. **Why used:** Lets IIS dispatch HTTP handler requests uniformly and lets `BulkDataImport` pass `IDbConnection`/`IDbTransaction` abstractions into repositories.
7. **Examiner Answer:** *"We don't define custom repository interfaces yet, but our `.ashx` handlers implement `IHttpHandler` and `IReadOnlySessionState`, and our transactional repositories accept `IDbConnection` and `IDbTransaction`."*

---

### 12. Delegates
1. **Definition:** A type-safe object holding a reference (pointer) to one or more methods with a matching signature.
2. **Used in NETRA (Explicit vs Framework):**
   - **Custom `delegate` keyword declarations:** **NONE** in NETRA.
   - **Framework Delegates Used Internally:** Every ASP.NET Web Forms event (`OnClick="btnSignIn_Click"`, `OnItemCommand="rptCases_ItemCommand"`) compiles under the hood into an `EventHandler` or `RepeaterCommandEventHandler` delegate! Also, every LINQ lambda (`c => c.Severity == "High"`) compiles into a `Func<CrimeCase, bool>` delegate.
3. **File & Line:** `Login.aspx` (L244) → `Login.aspx.cs` (L19); `Analytics.aspx.cs` (L81, L118).
4. **Actual Code (`Login.aspx` L244 & `Analytics.aspx.cs` L118):**
```html
<asp:Button ID="btnSignIn" runat="server" Text="SIGN IN ➔" OnClick="btnSignIn_Click" />
```
```csharp
int highCrit = cases.Count(c => c.Severity == "Critical" || c.Severity == "High");
```
5. **Line-by-Line:** At runtime, ASP.NET binds `btnSignIn.Click += new EventHandler(this.btnSignIn_Click)`. In `Analytics.aspx.cs`, `cases.Count(...)` receives a `Func<CrimeCase, bool>` delegate created from the lambda expression.
6. **Why used:** Connects UI clicks and dynamic LINQ predicates cleanly to C# methods without tight hardcoding.
7. **Examiner Answer:** *"We did not declare custom `delegate` types manually, because ASP.NET Web Forms event handlers like `btnSignIn_Click` (`EventHandler`) and LINQ lambdas (`Func<T, bool>`) already use delegates internally."*

---

### 13. Events and Event Handlers
1. **Definition:** An **event** is a notification signal fired when something happens (like a button click or page load); an **event handler** is the C# method subscribed to respond. *(Note: No custom `event` keyword is declared in NETRA; we use Web Forms lifecycle and control events.)*
2. **Used in NETRA?** **YES — extensively on every page!**
3. **File & Line:** `Global.asax.cs` (L14 `Application_Start`), `Login.aspx.cs` (L10 `Page_Load`, L19 `btnSignIn_Click`), `CrimeCases.aspx.cs` (L92 `rptCases_ItemCommand`), `InvestigationWorkspace.aspx.cs` (L59 `ddlSelectCase_SelectedIndexChanged`).
4. **Actual Code (`CrimeCases.aspx.cs`, L92–98):**
```csharp
protected void rptCases_ItemCommand(object source, RepeaterCommandEventArgs e)
{
    if (e.CommandName == "Inspect" && int.TryParse(Convert.ToString(e.CommandArgument), out int caseId))
    {
        LoadCaseDetail(caseId);
    }
}
```
5. **Line-by-Line:** When a user clicks an "Inspect" button inside the `rptCases` Repeater, ASP.NET raises `ItemCommand` and passes `e.CommandArgument` (the `CaseID`) into `rptCases_ItemCommand`.
6. **Why used:** Web Forms is an event-driven architecture where UI actions trigger specific C# handlers on the server.
7. **Examiner Answer:** *"ASP.NET Web Forms relies on events throughout—from `Application_Start` and `Page_Load` to button `OnClick`, dropdown `OnSelectedIndexChanged`, and `Repeater.OnItemCommand` handlers."*

---

### 14. `static` Keyword
1. **Definition:** Members or classes marked `static` belong to the *type itself* rather than an individual object instance (called via `ClassName.Method()` without `new`).
2. **Used in NETRA?** **YES.**
3. **File & Line:** `DAL/DbConnectionFactory.cs` (L7), `Security/PasswordHasher.cs` (L7), `Security/AuditService.cs` (L6), `App_Start/RouteConfig.cs` (L9), `AIAssistantHandler.ashx.cs` (L19 `SharedHttp`), `ImageInvestigation.aspx.cs` (L16 `AllowedExtensions`).
4. **Actual Code (`AIAssistantHandler.ashx.cs`, L19):**
```csharp
private static readonly HttpClient SharedHttp = new HttpClient { Timeout = TimeSpan.FromSeconds(25) };
```
5. **Line-by-Line:** Sharing a single `static readonly HttpClient` across all requests avoids opening/closing thousands of OS TCP sockets (`TIME_WAIT` exhaustion). Meanwhile, `PasswordHasher` and `DbConnectionFactory` are `static class` utilities holding stateless helper methods.
6. **Why used:** Saves memory/sockets for shared resources and provides clean helper utilities (`AuditService.Log`, `PasswordHasher.HashPassword`).
7. **Examiner Answer:** *"We use `static` classes for stateless utilities (`DbConnectionFactory`, `PasswordHasher`, `AuditService`) and `static readonly HttpClient SharedHttp` in `AIAssistantHandler.ashx.cs` to reuse HTTP connections safely."*

---

### 15. Partial Classes
1. **Definition:** Splitting one C# class definition across two or more `.cs` files using `partial class`; the compiler merges them into one class at build time.
2. **Used in NETRA?** **YES — every `.aspx` page and `Site.Master` uses it.**
3. **File & Line:** `Login.aspx.cs` (L8) + `Login.aspx.designer.cs`; `Site.Master.cs` (L6) + `Site.Master.designer.cs`.
4. **Actual Code (`Login.aspx.cs`, L8):**
```csharp
public partial class Login : System.Web.UI.Page
```
5. **Line-by-Line:** `Login.aspx.designer.cs` declares UI controls (`txtUsername`, `txtPassword`, `btnSignIn`), while `Login.aspx.cs` holds event code (`btnSignIn_Click`). Both share `public partial class Login`.
6. **Why used:** Keeps Visual Studio's auto-generated designer fields separated from developer-written business logic.
7. **Examiner Answer:** *"Every Web Forms page uses `partial class` so `.aspx.designer.cs` can store auto-generated server control declarations while `.aspx.cs` cleanly holds our event-handling code."*

---

### 16. Properties
1. **Definition:** Class members exposing `get`/`set` accessors to read or assign values safely (including auto-properties, `private set`, and expression-bodied `=>` read-only properties).
2. **Used in NETRA?** **YES.**
3. **File & Line:** `DAL/Models/CrimeCase.cs` (L7–22), `Default.aspx.cs` (L11–23), `Security/BaseAuthenticatedPage.cs` (L10–20), `GlobalSearchHandler.ashx.cs` (L55).
4. **Actual Code (`Security/BaseAuthenticatedPage.cs`, L10 & L18–20):**
```csharp
protected int CurrentUserId => Session["UserId"] is int id ? id : (int.TryParse(Convert.ToString(Session["UserId"]), out int parsed) ? parsed : 0);

protected bool IsAdmin =>
    CurrentUserRole.Equals("Administrator", StringComparison.OrdinalIgnoreCase) ||
    CurrentUserRole.Equals("Admin", StringComparison.OrdinalIgnoreCase);
```
5. **Line-by-Line:** `=>` defines read-only computed properties that dynamically read `Session` whenever accessed. In `DAL/Models/`, `{ get; set; }` properties let Dapper populate SQL columns seamlessly.
6. **Why used:** Provides clean syntax, read-only guards (`private set`), and automatic Dapper data binding.
7. **Examiner Answer:** *"We use auto-properties in all 14 `DAL/Models/` classes for Dapper mapping, `private set` properties on `Default.aspx.cs`, and expression-bodied properties like `CurrentUserId` in `BaseAuthenticatedPage`."*

---

### 17. Collections
1. **Definition:** Data structures in `System.Collections.Generic` storing groups of objects (`List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`, `KeyValuePair<TKey, TValue>`).
2. **Used in NETRA?** **YES.**
3. **File & Line:** `DAL/Repositories/CaseRepository.cs` (L12, L195, L221), `NetworkAnalysis.aspx.cs` (L71 `HashSet<int>`, L75 `List<object>`), `BulkDataImport.aspx.cs` (L70 `List<string>`).
4. **Actual Code (`CaseRepository.cs` L209 & `NetworkAnalysis.aspx.cs` L71):**
```csharp
return new Dictionary<string, int>
{
    ["TotalCases"] = (int)row.TotalCases, ...
};
...
var linkedCaseIds = new HashSet<int>(caseLinks.Select(cl => cl.CaseID));
```
5. **Line-by-Line:** `Dictionary<string, int>` returns named KPI counters cleanly; `HashSet<int>` gives $O(1)$ lookup speed when filtering cases linked to persons for the network graph; `List<T>` holds ordered query results.
6. **Why used:** Replaces fixed-size arrays with dynamic, fast, type-safe containers.
7. **Examiner Answer:** *"We use `List<T>` for repository query results, `Dictionary<string, int>` for Dashboard KPIs (`CaseRepository.GetDashboardKpis`), and `HashSet<int>` in `NetworkAnalysis.aspx.cs` for fast case-ID filtering."*

---

### 18. Generics
1. **Definition:** Parameterizing classes or methods with a type placeholder `<T>` so code works safely with any data type without boxing or casting errors.
2. **Used in NETRA?** **YES.**
3. **File & Line:** `DAL/Repositories/CaseRepository.cs` (L16 `Query<CaseStatus>`, L39 `Query<CrimeCase>`, L115 `ExecuteScalar<int>`), `DAL/Models/CrimeCase.cs` (L15 `decimal?` = `Nullable<decimal>`).
4. **Actual Code (`DAL/Repositories/CaseRepository.cs`, L64 & L115):**
```csharp
return conn.QueryFirstOrDefault<CrimeCase>(sql, new { CaseID = caseId });
...
return conn.ExecuteScalar<int>(sql, parameters);
```
5. **Line-by-Line:** Passing `<CrimeCase>` tells Dapper the exact return type at compile time, avoiding runtime casting mistakes. Similarly, `List<CrimeCase>` and `int?` (`Nullable<int>`) use .NET generic types.
6. **Why used:** Ensures compile-time type safety and eliminates casting bugs.
7. **Examiner Answer:** *"Dapper relies heavily on generics—methods like `conn.Query<CrimeCase>()` and `ExecuteScalar<int>()` give us compile-time type safety across every repository."*

---

### 19. LINQ (Language Integrated Query)
1. **Definition:** Built-in C# query operators (`Select`, `Where`, `GroupBy`, `OrderByDescending`, `Count`, `Any`, `Take`, `FirstOrDefault`) for filtering and aggregating collections.
2. **Used in NETRA?** **YES.**
3. **File & Line:** `Analytics.aspx.cs` (L81–118), `RiskAnalysis.aspx.cs` (L35–55), `NetworkAnalysis.aspx.cs` (L71–73), `Login.aspx.cs` (L55–56), `BaseAuthenticatedPage.cs` (L46).
4. **Actual Code (`Analytics.aspx.cs`, L81–83 & `RiskAnalysis.aspx.cs`, L35–42):**
```csharp
var catGroups = cases.GroupBy(c => c.CrimeType ?? "Other")
    .Select(g => new { Key = g.Key, Count = g.Count() })
    .OrderByDescending(g => g.Count).ToList();
```
5. **Line-by-Line:** Groups matching `CrimeCase` objects by `CrimeType`, projects an anonymous object `{ Key, Count }`, and sorts highest-volume categories first.
6. **Why used:** Replaces verbose nested loops with expressive, declarative analytics code.
7. **Examiner Answer:** *"We use LINQ extensively in `Analytics.aspx.cs` and `RiskAnalysis.aspx.cs` (`GroupBy`, `Select`, `OrderByDescending`, `Count`) to calculate category shares and district risk scores."*

---

### 20. Exception Handling
1. **Definition:** Catching and handling runtime errors safely using `try`, `catch`, and `throw` so the app either recovers gracefully or fails clearly.
2. **Used in NETRA?** **YES.**
3. **File & Line:** `BulkDataImport.aspx.cs` (L63–139), `AIAssistantHandler.ashx.cs` (L80–108), `ImageInvestigation.aspx.cs` (L64–96), `UserManagement.aspx.cs` (L68–112), `Security/AuditService.cs` (L10–19), `DAL/DbConnectionFactory.cs` (L14 `throw new InvalidOperationException`).
4. **Actual Code (`ImageInvestigation.aspx.cs`, L92–96 & `BulkDataImport.aspx.cs`, L132–139):**
```csharp
catch (Exception ex)
{
    ShowMessage("Invalid or corrupted image stream: " + ex.Message, isError: true);
    return;
}
```
5. **Line-by-Line:** If an uploaded file with `.jpg` extension actually contains corrupted bytes, `Image.FromStream` throws an exception; `catch` displays a red status banner instead of crashing IIS with a 500 error.
6. **Why used:** Protects transactional integrity (`tx.Rollback()`), keeps external AI/SMTP failures non-fatal, and handles invalid user uploads cleanly.
7. **Examiner Answer:** *"We use `try/catch` for transaction rollback in `BulkDataImport`, corrupted stream protection in `ImageInvestigation`, and graceful fallback in `AIAssistantHandler`."*

---

### 21. `sealed` Keyword
1. **Definition:** Prevents another class from inheriting from a `sealed class` (or stops subclasses from overriding a `sealed override` method).
2. **Used in NETRA?** **NOT USED** anywhere in the Web Forms codebase (`grep "sealed "` returns 0 matches).
3. **File & Line:** Not implemented in `Netra`.
4. **Conceptual Example (For comparison only—not in NETRA):**
```csharp
// Example concept (NETRA uses 'public class' / 'public static class' instead):
public sealed class AuditHelper { } // Cannot be inherited
```
5. **Explanation:** In `Netra.csproj`, utility classes were marked `static` (which implicitly cannot be inherited either!), and no non-static class needed `sealed`.
6. **Why used (generally):** Prevents unintended inheritance or improves JIT devirtualization slightly.
7. **Examiner Answer:** *"Honestly, we did not apply the `sealed` keyword to any class in this codebase. Our utility classes like `PasswordHasher` and `DbConnectionFactory` are `static`, which already prevents inheritance."*

---

### 22. `using` Statement and `IDisposable`
1. **Definition:** `IDisposable` defines `Dispose()` to release unmanaged resources (SQL connections, file streams, crypto handles, images). A `using (...) { ... }` block guarantees `Dispose()` runs automatically even if an exception is thrown.
2. **Used in NETRA?** **`using` statements: YES everywhere; custom `IDisposable` classes: NO** (we consume .NET's built-in `IDisposable` types).
3. **File & Line:** `CaseRepository.cs` (L20), `BulkDataImport.aspx.cs` (L60–61), `PasswordHasher.cs` (L20, L26), `ImageInvestigation.aspx.cs` (L49, L66–67), `ForgotPassword.aspx.cs` (L114, L122), `AIAssistantHandler.ashx.cs` (L39, L93).
4. **Actual Code (`ImageInvestigation.aspx.cs`, L66–67):**
```csharp
using (var ms = new MemoryStream(fileBytes))
using (var img = System.Drawing.Image.FromStream(ms))
{
    widthHeight = $"{img.Width} × {img.Height} px";
```
5. **Line-by-Line:** Both `MemoryStream` and GDI+ `Image` hold unmanaged OS memory handles (`IDisposable`). Wrapping them in `using` guarantees those handles are freed immediately when the block exits.
6. **Why used:** Prevents SQL connection pool exhaustion, file locks, and GDI+ memory leaks.
7. **Examiner Answer:** *"Every `SqlConnection`, `SqlTransaction`, `MemoryStream`, `Image`, `SmtpClient`, and crypto object in NETRA is wrapped in a `using` block so `IDisposable.Dispose()` closes connections and frees unmanaged memory immediately."*
