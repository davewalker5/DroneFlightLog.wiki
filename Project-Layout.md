## Components of the Drone Flight Log Database

The core database is distributed as a set of repos and associated NuGet packages, as follows:

| Repo | NuGet Package | Purpose |
| --- | --- | --- |
| [DroneFlightLogDb](https://github.com/davewalker5/DroneFlightLogDb/) | [DroneFlightLog.Data](https://www.nuget.org/packages/DroneFlightLog.Data/) | Entities and business logic |
| [DroneFlightLogDb](https://github.com/davewalker5/DroneFlightLogDb/) | [DroneFlightLog.Data.InMemory](https://www.nuget.org/packages/DroneFlightLog.Data.InMemory/) | EF database context for an in-memory database |
| [DroneFlightLogDb](https://github.com/davewalker5/DroneFlightLogDb/) | [DroneFlightLog.Data.Sqlite](https://www.nuget.org/packages/DroneFlightLog.Data.Sqlite/) | EF database context for a SQLite database |

It has the following ancillary repos: 

| Repo | Purpose |
| --- | --- |
| [DroneFlightLog.Api](https://github.com/davewalker5/DroneFlightLog.Api/) | ASP.NET Core Web API service for accessing a drone flight log database |
| [DroneFlightLog.Mvc](https://github.com/davewalker5/DroneFlightLog.Mvc/) | ASP.NET Core MVC user interface for accessing a drone flight log database via the REST service |
| [DroneFlightLog.Importer](https://github.com/davewalker5/DroneFlightLog.Importer/) | .NET Core console application for importing CSV data into a drone flight log database |

## DroneFlightLogDb Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| DroneFlightLog.Data | Class library | .NET Standard 2.1 | Entities and business logic |
| DroneFlightLog.Data.InMemory | Class library | .NET Standard 2.1 | In-Memory context and associated factory |
| DroneFlightLog.Data.Migrations | Class library | .NET Core 3.1 | Example application for creating the database using EF migrations |
| DroneFlightLog.Data.Sqlite | Class library | .NET Standard 2.1 | SQLite context and associated factory |
| DroneFlightLog.Data.Tests | MS Test | .NET Core 3.1 | Unit Tests |

## DroneFlightLog.Api Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| DroneFlightLog.Api | ASP.NET Core Web API | .NET Core 3.1 | Service implementation |
| DroneFlightLog.Users | Console | .NET Core 3.1 | Command line user management utility |

## DroneFlightLog.Mvc Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| DroneFlightLog.Mvc | ASP.NET Core MVC | .NET Core 3.1 | UI implementation |

## DroneFlightLog.Importer Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| DroneFlightLog.Importer | Console Application | .NET Core 3.1 | CSV importer implementation |
