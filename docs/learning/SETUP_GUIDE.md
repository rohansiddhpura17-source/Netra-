# NETRA — Local Setup & Run Guide

## 1. Platform Requirements

Because the final submission (`Netra.csproj`) targets **ASP.NET Web Forms on .NET Framework 4.8.1**, native compilation and IIS Express execution require **Windows**:

| Component | Required Version / Tool |
| :--- | :--- |
| **Operating System** | Windows 10 / Windows 11 (Visual Studio + .NET Framework 4.8.1) |
| **IDE** | Visual Studio 2022 (with *ASP.NET and web development* workload + *.NET Framework 4.8.1 development tools*) |
| **Database** | SQL Server Express LocalDB (`(localdb)\MSSQLLocalDB`) or SQL Server 2016+ / SSMS |
| **Package Restore** | NuGet (automatic inside Visual Studio or via `nuget restore Netra.slnx`) |

> **macOS / Linux Note:** During verification on macOS (`Apple Silicon`), `.NET 11 SDK` (`dotnet build`) fails with `MSB4019` (`Microsoft.WebApplication.targets` missing), and Mono `msbuild` (`16.10.1`) fails with `MSB3644` (`.NETFramework,Version=v4.8.1` reference assemblies missing). On macOS, use this folder for code reading, Git synchronization, and documentation—use a **Windows PC or Windows VM** to compile and run the Web Forms app.

---

## 2. Step-by-Step Setup on Windows

### Step 1: Clone or Pull the Repository
```powershell
git clone https://github.com/rohansiddhpura17-source/Netra-.git
cd Netra-
git checkout main
```

### Step 2: Create & Seed `NetraDB` in SQL Server
1. Start LocalDB (or open SQL Server Management Studio connected to `(localdb)\MSSQLLocalDB`):
   ```powershell
   sqllocaldb info MSSQLLocalDB
   sqllocaldb start MSSQLLocalDB
   ```
2. Open and execute **`NetraDB_Schema.sql`** (248 lines) via SSMS or `sqlcmd`:
   ```powershell
   sqlcmd -S "(localdb)\MSSQLLocalDB" -i NetraDB_Schema.sql
   ```
   This creates the `NetraDB` database, all **14 tables**, foreign keys, 3 roles, 4 case statuses, initial preferences/sessions, 2 sample cases (`NX-2049`, `CASE-892-A`), 2 sample alerts, and the initial seeded administrator row (`mkotecha581@rku.ac.in`, PBKDF2-SHA256 hashed).
   > **Note:** Check with your project administrator or reset a user's `PasswordHash` via `ForgotPassword.aspx` (local reset token mode works out-of-the-box when `SmtpHost` is empty in `Web.config`!) if you do not have the seeded plaintext password.

### Step 3: Verify `Web.config` Connection String
Open `Web.config` (lines 7–9) and confirm `NetraDB` matches your SQL Server instance:
```xml
<connectionStrings>
  <add name="NetraDB"
       connectionString="Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=NetraDB;Integrated Security=True;MultipleActiveResultSets=True;TrustServerCertificate=True;"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```
If using full SQL Server Express or Docker SQL Server, replace `Data Source=(localdb)\MSSQLLocalDB;Integrated Security=True;` with your local server/credentials (never commit real passwords to Git!).

### Step 4: Optional External Integrations (`Web.config` `appSettings`)
Lines 10–19 of `Web.config` define optional integrations (keep keys empty in Git):
- **AI Assistant LLM (`AIAssistantHandler.ashx.cs`):** Set `AIAssistantApiKey`, `AIAssistantEndpoint`, and `AIAssistantModel` locally. When `AIAssistantApiKey` is blank, the assistant automatically uses live SQL Server (`NetraDB`) fallback briefings.
- **SMTP Password Recovery (`ForgotPassword.aspx.cs`):** Set `SmtpHost`, `SmtpPort`, `SmtpUser`, `SmtpPassword`, and `SmtpFrom`. When `SmtpHost` is blank, recovery tokens are displayed/pre-filled locally for verification.

### Step 5: Restore NuGet Packages & Run in Visual Studio
1. Open **`Netra.slnx`** (or `Netra.csproj`) in Visual Studio 2022.
2. Right-click Solution → **Restore NuGet Packages** (restores Dapper `2.1.35`, Newtonsoft.Json `13.0.3`, Bootstrap `5.2.3`, jQuery `3.7.0`, FriendlyUrls, Web.Optimization, Roslyn CodeDom into `packages/`).
3. Press **F5** (or **Ctrl+F5**) to launch on **IIS Express** (`https://localhost:44306/Login.aspx`).

---

## 3. Troubleshooting Checklist

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `InvalidOperationException: Connection string 'NetraDB' is not configured` or SQL connection error | LocalDB stopped or `NetraDB_Schema.sql` not run | Run `sqllocaldb start MSSQLLocalDB` and execute `NetraDB_Schema.sql`. |
| Missing `packages\...` Roslyn / Dapper DLL errors | NuGet packages were excluded from `.gitignore` and not restored | Run `nuget restore Netra.slnx` or Visual Studio Restore NuGet Packages. |
| `401 Unauthorized` from `GlobalSearchHandler.ashx` or `AIAssistantHandler.ashx` | Session expired or browser not signed in | Sign in via `Login.aspx` first. |
| Charts / Crime Map do not load | No internet access for jsDelivr (`Chart.js`) or unpkg/CartoDB (`Leaflet`) CDNs | Verify internet connectivity for external CDN assets. |
