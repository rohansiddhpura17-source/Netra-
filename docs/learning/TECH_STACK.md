# NETRA — Technology Stack

Every technology listed below is verified directly against `Netra.csproj`, `packages.config`, `Web.config`, `NetraDB_Schema.sql`, and the `.aspx` / `.cs` source files in the repository.

---

## 1. Backend & Runtime Stack

| Layer | Technology | Version / Standard | Where Verified |
| :--- | :--- | :--- | :--- |
| **Language** | C# | C# 7.3+ (Roslyn CodeDom `2.0.1`) | `Netra.csproj` (line 102), `Web.config` (line 57) |
| **Runtime Framework** | .NET Framework | **4.8.1** (`v4.8.1`) | `Netra.csproj` (line 17), `Web.config` (line 22) |
| **Web Framework** | ASP.NET Web Forms + HTTP Handlers (`.aspx` + `.ashx`) | Web Forms 4.8.1 (`System.Web.UI.Page`, `IHttpHandler`) | `Global.asax.cs`, `Security/BaseAuthenticatedPage.cs`, `AIAssistantHandler.ashx.cs` |
| **URL Routing** | Microsoft.AspNet.FriendlyUrls | `1.0.2` | `packages.config` (lines 7–8), `App_Start/RouteConfig.cs` |
| **Bundling & Minification** | Microsoft.AspNet.Web.Optimization + WebGrease + Antlr | `1.1.3` / `1.6.0` / `3.5.0.2` | `packages.config` (lines 3, 11–12, 17), `App_Start/BundleConfig.cs` |
| **JSON Serialization** | Newtonsoft.Json | `13.0.3` | `packages.config` (line 16), `Default.aspx.cs`, `AIAssistantHandler.ashx.cs` |
| **Cryptography** | `System.Security.Cryptography` (`Rfc2898DeriveBytes`, `RandomNumberGenerator`, `SHA256`) | BCL (.NET 4.8.1) | `Security/PasswordHasher.cs`, `ForgotPassword.aspx.cs`, `ImageInvestigation.aspx.cs` |
| **Image & EXIF Inspection** | `System.Drawing.Image`, `PropertyItem` | BCL (.NET 4.8.1 GDI+) | `ImageInvestigation.aspx.cs` (lines 2–3, 67–89, 123–152) |
| **HTTP Client & Email** | `System.Net.Http.HttpClient`, `System.Net.Mail.SmtpClient` | BCL (.NET 4.8.1) | `AIAssistantHandler.ashx.cs` (line 19), `ForgotPassword.aspx.cs` (lines 114–128) |

---

## 2. Database & Data Access Stack

| Component | Technology | Version / Details | Where Verified |
| :--- | :--- | :--- | :--- |
| **Database Engine** | Microsoft SQL Server / LocalDB | SQL Server 2016+ / `(localdb)\MSSQLLocalDB` (`NetraDB`) | `NetraDB_Schema.sql` (line 3), `Web.config` (line 8) |
| **Database Driver** | ADO.NET `System.Data.SqlClient` | Built-in .NET 4.8.1 | `DAL/DbConnectionFactory.cs` (lines 3, 17) |
| **Micro-ORM** | **Dapper** | `2.1.35` | `packages.config` (line 5), `DAL/Repositories/*.cs` |
| **Query Language** | Transact-SQL (T-SQL) | Parameterized queries, `OFFSET/FETCH`, `SCOPE_IDENTITY()`, `IF EXISTS` upserts, transactions | `NetraDB_Schema.sql`, `DAL/Repositories/*.cs`, `BulkDataImport.aspx.cs` |

---

## 3. Frontend & Visualization Stack

| Component | Technology | Version | Usage in NETRA |
| :--- | :--- | :--- | :--- |
| **Markup & Layout** | HTML5 + ASP.NET Master Pages + Web Controls | ASP.NET Web Forms (`Site.Master`, `Site.Mobile.Master`) | Consistent sidebar, topbar, `<asp:Repeater>`, `<asp:GridView>`, `<asp:DropDownList>` |
| **Styling** | Custom CSS3 (`:root` CSS variables) + Bootstrap CSS | Bootstrap `5.2.3` + custom dark navy/cyan theme | `Site.Master` (lines 11–264), `Content/bootstrap*.css`, `Content/Site.css` |
| **Client-Side Scripting** | Vanilla JavaScript (`fetch` API, DOM events) + jQuery + Modernizr | jQuery `3.7.0`, Modernizr `2.8.3` | `Site.Master` (lines 340–391), `packages.config` (lines 6, 14), `AIAssistant.aspx` |
| **Charts** | **Chart.js** (via jsDelivr CDN) | `4.4.3` | `Default.aspx` (lines 4, 152–213), `Analytics.aspx` (lines 4, 128–159) |
| **GIS / Interactive Maps** | **Leaflet.js** + CartoDB `dark_all` Basemap Tiles | Leaflet `1.9.4` | `CrimeMap.aspx` (lines 4–5, 156–164), `InvestigationWorkspace.aspx` (lines 4–5, 114–117) |
| **Link Graph Visualization** | Custom Client-Side **SVG** Graph Renderer | Native DOM SVG `<line>`, `<circle>`, `<rect>`, `<text>` | `NetworkAnalysis.aspx` (lines 123–156) |

---

## 4. Optional External Services

- **OpenAI-Compatible Chat Completions API** (`AIAssistantHandler.ashx.cs`, lines 71–109): Configured via `Web.config` `appSettings` (`AIAssistantApiKey`, `AIAssistantEndpoint`, `AIAssistantModel`). Automatically falls back to live SQL Server summary generation (`BuildFallbackBriefing`) when no API key is configured or the endpoint is unreachable.
- **SMTP Mail Delivery** (`ForgotPassword.aspx.cs`, lines 102–135): Configured via `SmtpHost`, `SmtpPort`, `SmtpUser`, `SmtpPassword`, `SmtpFrom` in `Web.config`. Falls back to displaying/pre-filling the 30-minute reset token locally when `SmtpHost` is blank.

---

## 5. Development & Deployment Environment

- **IDE & Build Server:** Visual Studio 2022 / MSBuild (Windows) with IIS Express (`UseIISExpress: true`, SSL port `44306` in `Netra.csproj`, line 20).
- **Package Restore:** NuGet `packages.config` workflow (`nuget restore`).
- **Automated Tests:** **None present** in the repository (`find . -iname "*test*"` yields 0 files); functional checks were performed manually against LocalDB and IIS Express.
