# NETRA — Quick Revision (Project Fundamentals & Tech Stack)

This guide explains the big picture of **NETRA** in simple, clear English so you can answer Part 1 questions confidently in your viva.

---

## 1. What is NETRA?

- **Full Name:** **NETRA** — **Neural Threat Intelligence & Response Analytics**.
- **Type of System:** A centralized **crime intelligence, case management, and decision-support web application**.
- **Important Rule:** NETRA is a **decision-support system**, NOT an automated judge. It organizes cases, suspects, relationship networks, maps, and alerts so human officers and analysts can make informed decisions faster.

### What Problem Does It Solve?
In traditional investigation offices, crime data sits in disconnected places: paper FIR registers, Excel files, separate CCTV/photo folders, and manual logs. Because data is scattered:
1. Finding links between repeat suspects and older cases takes hours or gets missed.
2. Tracking where high-risk incidents cluster on a map is slow.
3. Knowing *who* viewed, edited, or exported sensitive records is difficult.

**NETRA solves this** by storing everything inside one normalized 14-table SQL Server database (`NetraDB`) behind a secure role-based web portal.

---

## 2. Purpose, Users (Roles), and Modules

### Users & Roles (`NetraDB_Schema.sql`, lines 222–225)
1. **Administrator (`RoleID = 1`):** Full system control—can access `UserManagement.aspx` to create, edit, activate, or deactivate accounts, monitor `AuditLogs.aspx`, and manage all modules.
2. **Intelligence Analyst (`RoleID = 2`):** Focuses on trends, hotspots, and networks—uses `Default.aspx` (Dashboard), `CrimeMap.aspx`, `Analytics.aspx`, `RiskAnalysis.aspx`, `NetworkAnalysis.aspx`, `AIAssistant.aspx`, and `Reports.aspx`.
3. **Investigating Officer (`RoleID = 3`):** Handles field case work—registers cases (`RegisterCase.aspx`), updates statuses and case notes (`CrimeCases.aspx`, `InvestigationWorkspace.aspx`), uploads evidence/forensic images (`ImageInvestigation.aspx`), and tracks alerts (`Alerts.aspx`).

### Core Modules (24 Web Forms Pages + 2 JSON Handlers)
- **Auth & Recovery:** `Login.aspx`, `ForgotPassword.aspx`
- **Core Case Work:** `Default.aspx` (Dashboard), `CrimeCases.aspx`, `RegisterCase.aspx`, `InvestigationWorkspace.aspx`
- **Intelligence & Analysis:** `CrimeMap.aspx`, `Analytics.aspx`, `RiskAnalysis.aspx`, `PersonsDirectory.aspx`, `PersonProfile.aspx`, `NetworkAnalysis.aspx`, `ImageInvestigation.aspx`, `AIAssistant.aspx`
- **Operations & Admin:** `Alerts.aspx`, `Reports.aspx`, `BulkDataImport.aspx`, `UserManagement.aspx`, `AuditLogs.aspx`, `Support.aspx`
- **Settings Suite:** `Settings.aspx`, `SecuritySettings.aspx`, `NotificationSettings.aspx`, `AppearanceSettings.aspx`, `SystemPreferences.aspx`
- **AJAX JSON Handlers:** `GlobalSearchHandler.ashx`, `AIAssistantHandler.ashx`

---

## 3. Technologies Used & Why We Chose Them

| Technology | Role in NETRA | Why We Chose It |
| :--- | :--- | :--- |
| **C#** | Server-side programming language | Strongly typed, object-oriented, built into .NET, works seamlessly with SQL Server and Visual Studio. |
| **.NET Framework 4.8.1** | Windows runtime & libraries | Stable enterprise platform for ASP.NET Web Forms, cryptography (`Rfc2898DeriveBytes`), and GDI+ image EXIF reading. |
| **ASP.NET Web Forms (`.aspx` + `.ashx`)** | Web UI framework & HTTP handlers | Rapid UI development with Master Pages, server controls (`Repeater`, `GridView`), validators, and fast `.ashx` JSON endpoints. |
| **SQL Server / LocalDB (`NetraDB`)** | Relational database (14 tables) | Strong ACID transactions, foreign keys, `OFFSET/FETCH` pagination, and easy local development via `(localdb)\MSSQLLocalDB`. |
| **Dapper `2.1.35`** | Micro-ORM (`DAL/Repositories/`) | Much faster and lighter than Entity Framework; maps T-SQL queries directly into C# models with built-in SQL-injection-safe parameters. |
| **Newtonsoft.Json `13.0.3`** | JSON serializer | Converts C# lists/objects into JSON for Chart.js, Leaflet.js, Network SVG graph, and `.ashx` AJAX APIs. |
| **Bootstrap `5.2.3` + Custom Dark CSS** | Responsive styling & layout | Gives a clean dark navy/cyan intelligence dashboard layout (`Site.Master`). |
| **Chart.js `4.4.3`** | Dashboard & Analytics charts | Renders interactive Line, Doughnut, and Bar charts in `Default.aspx` and `Analytics.aspx`. |
| **Leaflet.js `1.9.4`** | Interactive GIS Crime Map | Plots dark CartoDB map tiles and clickable severity pins in `CrimeMap.aspx` and `InvestigationWorkspace.aspx`. |
| **Custom SVG + Vanilla JS `fetch()`** | Network graph & Live search/AI | Draws interactive person-case link graphs (`NetworkAnalysis.aspx`) and calls `.ashx` handlers without full page reloads. |

---

## 4. ASP.NET vs .NET Framework vs C# vs Web Forms (Zero Confusion!)

Examiners love asking beginners to tell these four terms apart:

1. **C# (Language):** The programming language we write code in (classes, `if/else`, loops, methods, LINQ).
2. **.NET Framework 4.8.1 (Platform / Runtime):** The Windows platform and huge toolbox of ready-made classes (like `SqlConnection`, `SHA256`, `HttpClient`, `Session`) that runs compiled C# code.
3. **ASP.NET (Web Technology inside .NET):** The part of .NET used to build websites, web pages, and HTTP handlers running on a web server (IIS / IIS Express).
4. **ASP.NET Web Forms (Specific UI Framework inside ASP.NET):** The event-driven `.aspx` model that uses Master Pages, server controls (`<asp:Button>`), `ViewState`, and code-behind files (`Page.aspx.cs`)—similar in feel to desktop event programming (`btnSignIn_Click`).

---

## 5. Web Forms vs ASP.NET MVC (Key Differences)

| Feature | ASP.NET Web Forms (Used in Final NETRA) | ASP.NET MVC |
| :--- | :--- | :--- |
| **Files per screen** | `.aspx` (HTML/markup) + `.aspx.cs` (code-behind) + `.aspx.designer.cs` | Controller (`Controller.cs`) + Model + Razor View (`.cshtml`) |
| **Programming style** | **Event-driven** (`btnSignIn_Click`, `Page_Load`) | **Request/Action-driven** (HTTP GET/POST mapped to Controller action methods) |
| **State between requests** | Uses hidden **`ViewState`** + server controls automatically | Stateless HTTP (no `ViewState`); uses model binding & TempData |
| **HTML control** | Server controls generate HTML automatically (`runat="server"`) | Full direct control over raw HTML |
| **Unit testability** | Harder because code-behind is tied to `Page`, `Session`, and `Request` | Easier because Controllers are decoupled from `Page` |

---

## 6. Frontend vs Backend vs Database in NETRA

- **Frontend (Runs in the Browser):** HTML5, CSS3 (`Site.Master`, `Content/bootstrap.css`), Bootstrap `5.2.3`, jQuery `3.7.0`, Chart.js `4.4.3`, Leaflet.js `1.9.4`, SVG graph DOM code, and `fetch()` calls (`Site.Master` L351, `AIAssistant.aspx` L76).
- **Backend (Runs on the Server in C#):**
  - Security (`Security/BaseAuthenticatedPage.cs`, `PasswordHasher.cs`, `AuditService.cs`)
  - Page Event Logic (24 `.aspx.cs` files)
  - JSON Endpoints (`GlobalSearchHandler.ashx.cs`, `AIAssistantHandler.ashx.cs`)
  - Data Access Layer (`DAL/DbConnectionFactory.cs`, 14 Models, 6 Dapper Repositories)
- **Database (Persistent Storage):** Microsoft SQL Server (`NetraDB`) created by `NetraDB_Schema.sql` with **14 relational tables**.

---

## 7. Short, Memorable Viva Answers (Quick Flashcards)

1. **Q: What is NETRA in one sentence?**  
   *A:* NETRA is an ASP.NET Web Forms and SQL Server crime-intelligence platform that unifies case tracking, GIS mapping, analytics, relationship graphs, forensic image inspection, and audit logging to support investigators.
2. **Q: Why is C# different from .NET Framework?**  
   *A:* C# is the programming language, whereas .NET Framework 4.8.1 is the runtime environment and class library that executes C# code on Windows.
3. **Q: Why did you use Dapper instead of raw `SqlDataReader` everywhere?**  
   *A:* Dapper runs over ADO.NET `SqlConnection`, lets us write clean parameterized T-SQL, and maps SQL rows directly into C# model objects in one line without manual reader loops.
4. **Q: What happens if someone tries to open `CrimeCases.aspx` without logging in?**  
   *A:* `CrimeCases` inherits `BaseAuthenticatedPage`, whose `OnInit` checks `Session` and the `UserSessions` SQL table before `Page_Load`, immediately redirecting to `Login.aspx`.
5. **Q: Does NETRA declare suspects guilty automatically?**  
   *A:* No. NETRA is strictly a decision-support tool; all analytics, risk scores, and AI briefings assist authorized human officers.
