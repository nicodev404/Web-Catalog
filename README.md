# Web Catalog

<p align="center">
  <img src="https://img.shields.io/badge/C%23-8B5CF6?style=flat-square&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Web_Forms-8B5CF6?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/.NET_Framework_4.8-8B5CF6?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-8B5CF6?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-8B5CF6?style=flat-square&logo=bootstrap&logoColor=white" />
</p>

A web application developed with **C# and ASP.NET Web Forms**, designed to manage an online product catalog.

The application provides product management, advanced search and filtering, user authentication, and an administrative panel.

<p align="center">
  <img src="images/web-catalog.png" alt="Web Catalog Preview" width="850" />
</p>

---

## Features

- Product management (CRUD operations).
- User authentication and role-based authorization (User / Admin).
- Administrative panel.
- Dynamic product filters.
- Advanced search functionality.
- Product details and information.
- SQL Server database integration using stored procedures.
- Layered architecture.

## Technologies

| Technology | Purpose |
|---|---|
| C# | Programming language |
| ASP.NET Web Forms | Web development |
| .NET Framework 4.8 | Application framework |
| SQL Server | Database |
| Bootstrap | Responsive UI |
| HTML, CSS & JavaScript | Frontend |
| ADO.NET | Data access |

## Project Structure

The application follows a layered architecture:

| Project | Description |
|---|---|
| AppFinal | ASP.NET Web Forms application |
| Control | Business logic |
| Model | Data access and models |

## Getting Started

### Requirements

- Visual Studio (Windows).
- .NET Framework 4.8.
- SQL Server.

### Installation

Clone the repository:

```bash
git clone https://github.com/nicodev404/Web-Catalog.git
```

Open the solution file:

```text
TPFinalNivel3_CarranzaFabricio.sln
```

Configure the SQL Server database:

1. Create the `CATALOGO_WEB_DB` database.
2. Set up the required tables and stored procedures.
3. Configure the `cadenaConexion` connection string in `AppFinal/Web.config`.

Run the application using Visual Studio (`F5`).

## Live Demo

[View Web Catalog](https://nicodevwebcatalog.somee.com)

---

## Author

**NicoDev**

[GitHub](https://github.com/nicodev404)
