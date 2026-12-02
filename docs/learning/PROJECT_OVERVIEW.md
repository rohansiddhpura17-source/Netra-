# NETRA — Project Overview

## 1. What is NETRA?

**NETRA** (**Neural Threat Intelligence & Response Analytics**) is a web-based crime intelligence, case management, and decision-support application built for authorized investigators, intelligence analysts, and system administrators.

It centralizes crime case records, persons of interest, relationship networks, geographic incident mapping, forensic image metadata extraction, anomaly/risk scoring, operational alerts, bulk CSV ingestion, and security audit logs into a single SQL Server-backed web platform.

> **Core Decision-Support Principle:**  
> NETRA assists human investigators by organizing records, highlighting patterns, and summarizing live database context. It does **not** automatically declare guilt, execute law-enforcement actions, or replace authorized human judgment.

---

## 2. Problem Statement & Objectives

### Problem
In typical investigation workflows, information is scattered across spreadsheets, paper logs, disconnected maps, and separate folders:
- Searching across cases and suspects takes time.
- Identifying links between repeat offenders and open cases is manual.
- Tracking who viewed, edited, or exported sensitive records lacks accountability.

### Objectives of NETRA
1. **Centralize Data:** Store cases, notes, suspects, relationships, alerts, preferences, sessions, and audit logs in a normalized 14-table SQL Server database (`NetraDB`).
2. **Accelerate Triage & Analysis:** Provide an executive Intelligence Dashboard, interactive crime map (Leaflet.js), trend charts (Chart.js), district risk scoring, and an SVG relationship network graph.
3. **Support Investigation Workflows:** Offer an end-to-end Case Investigation Workspace, forensic EXIF image hashing/extraction, bulk transactional CSV ingestion, and CSV report exporting.
4. **Enforce Security & Accountability:** Authenticate users with salted PBKDF2-SHA256 passwords, track active server sessions in SQL Server, enforce Role-Based Access Control (RBAC), and log security/operational actions in `AuditLogs`.

---

## 3. User Roles in NETRA

Defined in `NetraDB_Schema.sql` (lines 222–225) and enforced via `BaseAuthenticatedPage.RequireRole(...)` (`Security/BaseAuthenticatedPage.cs`, lines 42–55):

| RoleID | Role Name | Intended Access Scope |
| :--- | :--- | :--- |
| `1` | **Administrator** | Full system access including `UserManagement.aspx` (creating, editing, activating/deactivating accounts), RBAC role assignment, audit monitoring, and all operational modules. |
| `2` | **Intelligence Analyst** | Analytical and investigative access across Dashboard, Crime Map, Analytics, Risk Analysis, Network Analysis, AI Assistant, Reports, and Case workflows. |
| `3` | **Investigating Officer** | Field-level investigation access for registering cases, updating case statuses, recording notes, uploading evidence/forensic images, and managing alerts. |

---

## 4. High-Level System Diagram

```mermaid
flowchart TD
    U["Authorized User (Browser)"] -->|HTTPS / Forms PostBack| IIS["ASP.NET Web Forms (.NET Framework 4.8.1)"]
    U -->|AJAX Fetch JSON| ASHX["ASHX HTTP Handlers (GlobalSearch / AIAssistant)"]

    subgraph WebLayer["Presentation & Security Layer"]
        Master["Site.Master (Sidebar, Topbar, Global Search)"]
        AuthGuard["Security/BaseAuthenticatedPage.cs (Session & RBAC Guard)"]
        Crypto["Security/PasswordHasher.cs (PBKDF2-SHA256)"]
        Audit["Security/AuditService.cs"]
    end

    subgraph DataLayer["Data Access Layer (DAL)"]
        Factory["DAL/DbConnectionFactory.cs"]
        Repos["6 Dapper Repositories (Case, Person, Alert, User, Audit, Settings)"]
        Models["14 Strongly-Typed C# Models"]
    end

    subgraph External["External & Database Services"]
        SQL[("Microsoft SQL Server: NetraDB (14 Tables)")]
        LLM["Optional OpenAI-Compatible Chat API"]
        CDN["Leaflet Maps + CartoDB Tiles + Chart.js"]
    end

    IIS --> Master
    IIS --> AuthGuard
    AuthGuard --> Repos
    ASHX --> Repos
    ASHX -->|Fallback or Bearer API| LLM
    Master --> CDN
    Repos --> Factory
    Factory --> SQL
    Audit --> Repos
```

---

## 5. Repository Ecosystem Context

To avoid confusion during university evaluation or future work, here is how the GitHub repositories relate:

1. **Authoritative Final Submission (`Meet-Kotecha/Netra`):**  
   - URL: `https://github.com/Meet-Kotecha/Netra`  
   - Technology: **ASP.NET Web Forms (.NET Framework 4.8.1)** + **Dapper** + **SQL Server (`NetraDB`)**.  
   - `main` branch commit `50ab568813c2208a1cbe22d17e357f402669f304` (93 commits by Meet Kotecha, Digvijay Vaghela, and Rohan Siddhpura).
2. **Synchronized Fork (`rohansiddhpura17-source/Netra-`):**  
   - URL: `https://github.com/rohansiddhpura17-source/Netra-`  
   - `main` is synchronized identically to `Meet-Kotecha/Netra` (`50ab568`), while `docs/learning-guide` holds this comprehensive study and interview documentation suite.
3. **Independent Earlier Prototype (`rohansiddhpura17-source/NETRA`):**  
   - A separate, earlier ASP.NET Core 10 MVC prototype maintained independently on external storage (`PortableSSD`) and left untouched.
