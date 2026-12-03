<div align="center">

# Nataraki Car Rental

**Fleet scheduling and record management system**

[Repository](https://github.com/ImNatHarvey/Nataraki-Car-Rental) · [Releases](https://github.com/ImNatHarvey/Nataraki-Car-Rental/releases)

</div>

## Overview

Nataraki Car Rental is a Windows desktop application for vehicle reservations, rental transactions, customer records, fleet maintenance and business reporting. The system consolidates daily rental operations into a centralized SQL Server database.

## 👥 Collaborators

<div align="center">

<table>
  <tr>
    <td align="center"><a href="https://github.com/ImNatHarvey"><img src="https://github.com/ImNatHarvey.png" width="76" alt="@ImNatHarvey"/><br/><sub><b>@ImNatHarvey</b></sub></a></td>
    <td align="center"><a href="https://github.com/xtyannn"><img src="https://github.com/xtyannn.png" width="76" alt="@xtyannn"/><br/><sub><b>@xtyannn</b></sub></a></td>
    <td align="center"><a href="https://github.com/uncletylr"><img src="https://github.com/uncletylr.png" width="76" alt="@uncletylr"/><br/><sub><b>@uncletylr</b></sub></a></td>
    <td align="center"><a href="https://github.com/Ash-289257"><img src="https://github.com/Ash-289257.png" width="76" alt="@Ash-289257"/><br/><sub><b>@Ash-289257</b></sub></a></td>
  </tr>
</table>

</div>

## Project preview

<!-- INSERT PROJECT COVER HERE: Login screen. Drag the image onto a blank line below this comment in the GitHub editor. -->
![Application preview 2](https://github.com/user-attachments/assets/fefb0db6-284b-4dd5-9187-54af6ec0a485)
![Application preview 3](https://github.com/user-attachments/assets/75353505-a403-4ed4-ae85-10cc9264b5e2)
![Application preview 4](https://github.com/user-attachments/assets/753623c3-5d60-46c9-96bd-1a37ee83ca2c)
![Application preview 5](https://github.com/user-attachments/assets/35f99e48-ab65-4e12-92e1-c1502b0cd9a9)


## Features

| Module | Capabilities |
| --- | --- |
| Fleet | Vehicle records, availability, garage and scheduling |
| Rental | Reservations, overlap validation, payments and return processing |
| Customers | Customer records and associated rental history |
| Maintenance | Maintenance scheduling and offsite tracking |
| Analytics | Revenue and operational reporting, dashboards and charts |
| Administration | User roles, authorization, system settings and activity logs |

## Technology stack

| Layer | Technologies |
| --- | --- |
| Desktop UI | C#, WinForms, ReaLTaiizor, FontAwesome.Sharp |
| Visualization | LiveCharts2, Leaflet.js integration |
| Business logic | FluentValidation, BCrypt.Net |
| Data access | Dapper, Microsoft.Data.SqlClient, FluentMigrator |
| Database | Microsoft SQL Server |

## Architecture

```mermaid
flowchart LR
    A[WinForms presentation] --> B[Business logic and validation]
    B --> C[Data access and repositories]
    C --> D[(SQL Server)]
```

The presentation layer handles navigation, forms and dashboards; business logic enforces reservations, rental and authorization rules; repositories handle SQL operations and persistence.

## Getting started

**Requirements:** Windows, compatible .NET Desktop Runtime, SQL Server. For development, use Visual Studio with desktop development tools; SSMS is useful for database administration.

### Install the release

1. Open [Releases](https://github.com/ImNatHarvey/Nataraki-Car-Rental/releases). The previous README links to [release 2.0.0](https://github.com/ImNatHarvey/Nataraki-Car-Rental/releases/tag/2.0.0).
2. Download and extract the application ZIP.
3. Ensure SQL Server is running and configure the application's database connection.
4. Launch `NatarakiCarRental.exe`.

### Build from source

```bash
git clone https://github.com/ImNatHarvey/Nataraki-Car-Rental.git
cd Nataraki-Car-Rental
```

Open `NatarakiCarRental.sln` in Visual Studio, configure the database instance and connection, restore NuGet packages, build the solution and run with F5 (or Ctrl+F5 without debugging). Check the project's target framework before installing a runtime.

## Documentation and limitations

The application requires a working SQL Server connection. Use synthetic customer and vehicle records when demonstrating the system. The README describes application functionality; live vehicle tracking accuracy and production readiness are not independently verified here.

- [Repository](https://github.com/ImNatHarvey/Nataraki-Car-Rental)
- [Release downloads](https://github.com/ImNatHarvey/Nataraki-Car-Rental/releases)
