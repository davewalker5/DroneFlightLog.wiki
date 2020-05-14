## Namespace

The package, library and namespace for a SQLite database is:

```csharp
DroneFlightLog.Data.Sqlite
```

## Prerequisites

### Creating the SQLite Database

Prior to capturing data to a SQLite database, you must ensure:

* The database file has been created
* The Entity Framework Core migrations have been run to set up the database tables required by the capture

The [DroneFlightLogDb](https://github.com/davewalker5/DroneFlightLogDb) repository includes a database management tool that includes an option that completes the above actions for you.

To use the tool, first edit the "appsettings.json" file in the "DroneFlightLog.Manager" folder and set the location where you want the database to be created:

```json
{
  "ConnectionStrings": {
    "DroneLogDb": "Data Source=<path>/droneflightlog.db"
  }
}
```

Open a terminal window, change to your working copy of the DroneFlightLog.Manager project and enter the following commands to build the project and show its "usage" message:

```
dotnet build
dotnet run
```

The output from the "run" command should look similar to the following:

```
Drone Flight Log Database Management 1.0.0.0
Usage:
[1] DroneFlightLog.Manager add username password
[2] DroneFlightLog.Manager setpassword username password
[3] DroneFlightLog.Manager delete username
[4] DroneFlightLog.Manager update
```

Create the database in the location specified in the appsettings.json file by running the following command:

```
dotnet run -- update
```

The output should be similar to the following:

```
Drone Flight Log Database Management 1.0.0.0
Applied the latest database migrations
```

### Configuring Your Application Settings File

Any application that wishes to use the database should have an appsettings.json file configured as described above with the "DroneLogDb" connection string pointing to a copy of the database created above.

## Writing to the Database

Please see the information in the [Using the Database Business Logic](https://github.com/davewalker5/DroneFlightLogDb/wiki/Using-the-Business-Logic) page.

## Querying the Data

Please see the information in the [Using the Database Business Logic](https://github.com/davewalker5/DroneFlightLogDb/wiki/Using-the-Business-Logic) page.