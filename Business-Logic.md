## Overview

The data is divided into the following projects:

| Project Name                 | Contents                                         |
| ---------------------------- | ------------------------------------------------ |
| DroneFlightLog.Data          | Entities and business logic                      |
| DroneFlightLog.Data.InMemory | In-Memory context and associated factory         |
| DroneFlightLog.Data.Manager  | Database and user management console application |
| DroneFlightLog.Data.Sqlite   | SQLite context and associated factory            |
| DroneFlightLog.Data.Tests    | Unit Tests                                       |

## Database Factory

The DroneFlightLog.Data namespace includes the entities, interface definitions and business logic for reading and writing drone flight data.

The business logic includes a "factory" class that is the sole entry point for applications wishing to use the business logic, exposing and co-ordinating the other business logic classes that are only visible internally.

## Creating a Drone Flight Log Business Logic Factory

- Reference the DroneFlightLog.Data library
- Reference the DroneFlightLog.Data._DBMS_ library appropriate for your DBMS
- Create a database context
- Create a Drone Flight Log Factory

The following are the using statements for a SQLite database:

```csharp
using DroneFlightLog.Data.Entities;
using DroneFlightLog.Data.Exceptions;
using DroneFlightLog.Data.Factory;
using DroneFlightLog.Data.Interfaces;
using DroneFlightLog.Data.Sqlite;
```

The following code snippet creates the factory:

```csharp
DroneFlightLogDbContext context = new DroneFlightLogDbContextFactory().CreateDbContext(null);
IDroneFlightLogFactory<DroneFlightLogDbContext> factory = new DroneFlightLogFactory<DroneFlightLogDbContext>(context);
```

Depending on your application, the context may be injected rather than being created using the context factory.

## Reading Data

By way of example, the following reads and displays a list of all the manufacturers in the database:

```csharp
IEnumerable<Manufacturer> manufacturers = factory.Manufacturers.GetManufacturers();
foreach (var manufacturer in manufacturers)
{
    Console.WriteLine(manufacturer.Name);
}
```

## Writing Data

Again, by way of example, the following adds a new manufacturer to the database:

```csharp
Manufacturer manufacturer = factory.Manufacturers.AddManufacturer("DJI");
factory.Context.SaveChanges();
```

## Saving Changes

**Note that none of the factory methods call the SaveChanges() method on the context, to commit changes to the database**.

It is therefore the consumers responsibility to save changes at appropriate points, as per the example given above. This gives the calling application control over the batching of database operations into transactions.
