## Business Logic Overview

Internally, the logic for accessing the drone flight log data is implemented in a number of classes in the DroneFlightLog.Data.Logic namespace.

These classes are marked as internal and for consuming applications the business logic is accessed using an instance of the DroneFlightLogFactory class in the DroneFlightLog.Data.Factory.

The factory class exposes the following properties:

| Property | Type | Comments |
| --- | --- | --- |
| Context | IDroneFlightLogDbContext | Database context passed to the factory  on instantiation |
| Addresses | IAddressManager | Exposes methods for reading and creating operator addresses |
| Drones | IDroneManager | Exposes methods for reading and creating drones |
| Flights | IFlightManager | Exposes methods for reading and creating flights |
| Locations | ILocationManager | Exposes methods for reading and creating flight locations |
| Manufacturers | IManufacturerManager | Exposes methods for reading and creating manufacturers |
| Models | IModelManager | Exposes methods for reading and creating drone models |
| Operators | IOperatorManager | Exposes methods for reading and creating operators |
| Properties | IFlightPropertyManager | Exposes methods for reading and creating named flight properties and property values |

## Creating a Drone Flight Log Business Logic Factory

* Reference the DroneFlightLog.Data library
* Reference the DroneFlightLog.Data._DBMS_ library appropriate for your DBMS
* Create a database context
* Create a Drone Flight Log Factory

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

Again, by  way of example, the following adds a new manufacturer to the database:

```csharp
Manufacturer manufacturer = factory.Manufacturers.AddManufacturer("Airbus");
factory.Context.SaveChanges();
```

## Saving Changes

__Note that none of the factory methods call the SaveChanges() method on the context, to commit changes to the database__.

It is therefore the consumers responsibility to save changes at appropriate points, as per the example given above. This gives the calling application control over the batching of database operations into transactions.

## Exceptions

TO BE COMPLETED
