# Summer Internship Projects — Duru Bilişim

[![Language: C#](https://img.shields.io/badge/Language-C%23-512BD4?logo=csharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![.NET Framework 4.7.2](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4)](https://dotnet.microsoft.com/)
[![.NET 6.0](https://img.shields.io/badge/.NET-6.0%20Web%20API-512BD4)](https://dotnet.microsoft.com/)
[![EF Core 7](https://img.shields.io/badge/EF%20Core-7.0-512BD4)](https://learn.microsoft.com/en-us/ef/core/)
[![Internship Report](https://img.shields.io/badge/Report-PDF-D93831)](docs/reports/summer-internship-report.pdf)

> **Language:** English Showcase | [Türkçe Özet](#-türkçe-özet)

A monorepo containing the C# / .NET applications developed during my first mandatory summer internship (**SE 300 / SE 399 — Summer Practice I**) as an **Atılım University Software Engineering** student at **Duru Bilişim** (*Duru Information Technologies Ltd. Şti.*), together with the official internship report.

---

## Internship Overview

| Detail | Description |
| :--- | :--- |
| **Student** | Samet Çolak |
| **University & Department** | Atılım University — Faculty of Engineering, Department of Software Engineering |
| **Course / Scope** | SE 300 / First Summer Internship (*SE 399 Summer Practice I*) |
| **Company** | **Duru Bilişim** (Duru Information Technologies Ltd. Şti. — Hacettepe University Technocity) |
| **Duration** | July 31, 2023 – August 25, 2023 (20 working days) |
| **Internship Report** | [View Full Report (PDF)](docs/reports/summer-internship-report.pdf) |

**About Duru Bilişim:** Operating since 2000 (and based at Hacettepe University Technocity since 2017), Duru Bilişim develops software solutions for building inspection organizations, construction laboratories, and municipalities across Turkey (such as *YapDen*, *D-MAKS*, and *D-İMAR*). During the internship, I gained hands-on exposure to software testing workflows (manual & automated QA), C# desktop/CLI automation, and ASP.NET Core RESTful API development.

---

## Repository Structure

```text
summer-internship-projects/
├── docs/
│   └── reports/
│       └── summer-internship-report.pdf   # Official SE 399 Summer Practice I Report
├── src/
│   ├── folder-cleaner/                    # Project 1: Recursive File Retention CLI / Desktop Tool
│   │   ├── KlasorTemizle.sln
│   │   ├── KlasorTemizle.csproj           # .NET Framework 4.7.2 console automation app
│   │   ├── Program.cs                     # CLI & interactive modes, recursive cleanup, audit logging
│   │   ├── App.config
│   │   └── Properties/AssemblyInfo.cs
│   └── bookstore-web/                     # Project 2: Book Store ASP.NET Core Web API
│       ├── bsStoreApp.sln
│       └── WebApi/
│           ├── WebApi.csproj              # .NET 6.0 Web API + EF Core 7 + Swashbuckle
│           ├── Program.cs                 # App host, DI container, DbContext, Swagger pipeline
│           ├── Models/Book.cs             # Book domain model (Id, Title, Price)
│           ├── Repositories/
│           │   └── RepositoryContext.cs   # EF Core DbContext (DbSet<Book>)
│           ├── Migrations/                # Code-First SQL Server migration (startPoint)
│           ├── Properties/launchSettings.json
│           └── appsettings.json
├── .gitignore
└── README.md
```

---

## Projects

### 1. Folder Cleaner (`src/folder-cleaner/`)

A Windows desktop/console automation utility written in **C# (.NET Framework 4.7.2)** designed to enforce per-folder file retention policies across nested directory trees.

#### Key Features & Architecture
- **Recursive Directory Traversal:** Traverses a root directory and all nested subdirectories via `ProcessFolders` using `System.IO.Directory` and `System.IO.DirectoryInfo`.
- **Extension-Based Retention Policy:** Filters files by a specified extension (automatically normalizing leading `.`), sorts them by `LastWriteTime` descending with **LINQ** (`OrderByDescending` → `Skip(maxFilesToKeep)`), keeps only the `N` newest files per directory, and deletes older excess files via `File.Delete`.
- **Dual Execution Modes:**
  - **Command-Line Mode (Automation-Ready):** Accepts 4 flags (`-y`, `-a`, `-u`, `-l`) so it can be scheduled periodically with Windows Task Scheduler or external timer tools.
  - **Interactive Console Mode (`NullArgs`):** Prompts step-by-step for folder path, extension, retention count, and log location when launched without arguments.
- **Audit Logging:** Appends session timestamps, per-directory start/end markers, and every deleted file's full path to a log file using `System.IO.StreamWriter` / `FileStream`. If no custom log path is provided, a dated log file (`Log <date>.txt`) is created next to the executable via `Assembly.GetExecutingAssembly().Location`.

#### Tech Stack
- **Language & Runtime:** C#, .NET Framework 4.7.2
- **File Management & Query Layer:** `System.IO`, `System.Linq`, `System.Reflection`

#### Build & Run
1. Open [`src/folder-cleaner/KlasorTemizle.sln`](src/folder-cleaner/KlasorTemizle.sln) in **Visual Studio** (or build with MSBuild):
   ```powershell
   msbuild src/folder-cleaner/KlasorTemizle.sln /p:Configuration=Release
   ```
2. Run in **Interactive Mode** (double-click or run with no arguments):
   ```powershell
   .\src\folder-cleaner\bin\Release\KlasorTemizle.exe
   ```
3. Or run in **CLI / Automation Mode** with all 4 arguments:
   ```powershell
   .\src\folder-cleaner\bin\Release\KlasorTemizle.exe -y="C:\TargetFolder" -a=5 -u=txt -l="C:\Logs\cleanup.txt"
   ```
   | Flag | Description | Example |
   | :--- | :--- | :--- |
   | `-y=` | Root directory path to clean recursively | `-y="C:\Backups"` |
   | `-a=` | Number of most recent files to retain per folder | `-a=5` |
   | `-u=` | Target file extension to filter | `-u=txt` |
   | `-l=` | Output log file path (auto-created next to `.exe` if empty) | `-l="C:\Logs\log.txt"` |

---

### 2. Book Store Web Application (`src/bookstore-web/`)

An **ASP.NET Core 6.0 Web API** backend (`bsStoreApp`) built with **C#** and **Entity Framework Core 7** to model and persist bookstore records in SQL Server LocalDB, documented interactively with Swagger/OpenAPI.

#### Key Features & Architecture
- **Domain Model (`Models/Book.cs`):** Defines the `Book` entity with `Id` (`int`), `Title` (`string`), and `Price` (`decimal`).
- **Data Access Layer (`Repositories/RepositoryContext.cs`):** Implements EF Core's `DbContext` exposing `DbSet<Book> Books`, wired via dependency injection (`AddDbContext<RepositoryContext>`) with `Microsoft.EntityFrameworkCore.SqlServer`.
- **Code-First Migrations (`Migrations/`):** Includes the initial migration (`20230816094316_startPoint`) generating the `Books` table (`Id` identity PK, `Title` `nvarchar(max)`, `Price` `decimal(18,2)`) on SQL Server LocalDB (`bsStoreApp`).
- **API Documentation & Pipeline (`Program.cs`):** Configures controllers, HTTPS redirection, authorization middleware, and **Swagger / OpenAPI** (`Swashbuckle.AspNetCore`) for interactive endpoint testing during development.
- **Internship Scope Note:** As detailed in Section 4.3 of the [internship report](docs/reports/summer-internship-report.pdf), the broader bookstore exercise also covered RESTful CRUD controller actions (`GET`, `POST`, `PUT`, `DELETE` on `/api/books`), HTTP status code semantics (`200`, `201`, `204`, `400`, `404`), and a client form (`CallAPI`) communicating with the localhost API. This repository preserves the EF Core + SQL Server Web API solution (`bsStoreApp`).

#### Tech Stack
- **Language & Framework:** C#, ASP.NET Core 6.0 Web API (`net6.0`)
- **Data Access & ORM:** Entity Framework Core 7.0.10 (`Microsoft.EntityFrameworkCore`, `.SqlServer`, `.Design`, `.Tools`)
- **Database:** SQL Server LocalDB (`(localdb)\MSSQLLocalDB`)
- **API Docs:** Swashbuckle / Swagger UI (`Swashbuckle.AspNetCore` 6.5.0)

#### Setup & Run
**Prerequisites:** [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) (or Visual Studio 2022) and SQL Server LocalDB.

1. Navigate to the API project directory:
   ```powershell
   cd src/bookstore-web/WebApi
   ```
2. Verify the connection string key in `appsettings.json` (`"sqlConnection"`) matches `Program.cs` before applying migrations *(note: `Program.cs` currently reads `"sqlConection"` with a single `n`)*.
3. Restore dependencies and apply EF Core migrations to create the `bsStoreApp` database:
   ```powershell
   dotnet restore
   dotnet ef database update
   ```
4. Start the Web API:
   ```powershell
   dotnet run
   ```
5. Open Swagger UI in your browser:
   - HTTPS: `https://localhost:7074/swagger`
   - HTTP: `http://localhost:5055/swagger`

---

## Internship Report

The complete academic internship report submitted to Atılım University's Department of Software Engineering is available here:

- **[`docs/reports/summer-internship-report.pdf`](docs/reports/summer-internship-report.pdf)** — *SE 399 Summer Practice I Report* (October 14, 2023)
  - Company profile and sector milestones of Duru Bilişim
  - Onboarding & software testing overview (manual and automated testing)
  - Technical walkthrough of **Folder Cleaner** (recursive logic and CLI arguments)
  - Technical walkthrough of **Book Store Application** (REST API HTTP methods, Swagger UI, client form, and MVC layout)
  - Conclusions and industry takeaways

---

## 🇹🇷 Türkçe Özet

Bu depo, **Atılım Üniversitesi Yazılım Mühendisliği Bölümü** **SE 300 / İlk Yaz Stajı** (*SE 399 Summer Practice I*) kapsamında **31 Temmuz – 25 Ağustos 2023** tarihleri arasında (20 iş günü) Hacettepe Üniversitesi Teknokent bünyesinde faaliyet gösteren **Duru Bilişim** (*Duru Bilişim Teknolojileri Ltd. Şti.*) firmasında tamamladığım staj süresince geliştirdiğim C# / .NET projelerini ve staj raporunu içermektedir.

### Depodaki Projeler

1. **Folder Cleaner (`src/folder-cleaner/`):**
   - **Ne Yapar?** Belirtilen bir kök klasör ve tüm alt klasörleri özyinelemeli (*recursive*) olarak tarar; seçilen dosya uzantısına sahip dosyaları son değiştirilme tarihine (`LastWriteTime`) göre **LINQ** ile sıralar, klasör başına en güncel `N` adet dosyayı koruyup daha eski dosyaları siler ve silinen tüm dosyaları tarih/saat damgalı bir log dosyasına kaydeder.
   - **Teknolojiler:** C#, .NET Framework 4.7.2, `System.IO`, `System.Linq`, `System.Reflection`.
   - **Kullanım Modları:** Hem doğrudan etkileşimli konsol üzerinden hem de zamanlanmış görevlerle (Windows Görev Zamanlayıcı vb.) çalışabilecek şekilde `-y`, `-a`, `-u`, `-l` komut satırı parametreleriyle çalıştırılabilir.

2. **Book Store Web Application (`src/bookstore-web/`):**
   - **Ne Yapar?** Kitap kayıtlarını (`Book`: `Id`, `Title`, `Price`) yönetmek üzere tasarlanmış **ASP.NET Core 6.0 Web API** (`bsStoreApp`) backend uygulamasıdır. **Entity Framework Core 7** Code-First yaklaşımı, SQL Server LocalDB veritabanı bağlantısı, başlangıç migrasyonu (`startPoint`) ve geliştirme ortamında etkileşimli test için **Swagger / OpenAPI** arayüzünü içerir. Staj raporunda ayrıca RESTful CRUD uç noktaları (`GET`, `POST`, `PUT`, `DELETE`) ve localhost API ile haberleşen istemci form (*CallAPI*) tasarımı belgelenmiştir.
   - **Teknolojiler:** C#, ASP.NET Core 6.0 Web API, Entity Framework Core 7.0.10, SQL Server LocalDB, Swashbuckle (Swagger).

### Staj Raporu
- Staj sürecinin, şirket tanıtımının ve geliştirilen uygulamaların ekran görüntüleriyle anlatıldığı resmi staj raporuna buradan ulaşabilirsiniz: **[`docs/reports/summer-internship-report.pdf`](docs/reports/summer-internship-report.pdf)**
