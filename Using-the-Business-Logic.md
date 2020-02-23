## Implementation Overview

The flight log database is implemented in C# and uses Entity Framework Core.

The DroneFlightLog.Data namespace includes the entities, interface definitions and business logic for reading and writing drone flight data. The business logic includes a "factory" class that is the sole entry point  for applications wishing to use the business logic, exposing and co-ordinating the other business logic classes that are only visible internally.

Separate DroneFlightLog.Data._DBMS_ namespaces contain implementations of the database context and associated context factory for each supported DBMS.

## Business Logic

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
| Users | IUserManager | Exposes methods for authenticating and managing registered users of the application |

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

The following custom exceptions may be thrown if an error condition is  encountered while using the business logic:

| Type | Meaning  |
| --- | --- |
| AddressExistsException | An attempt has been made to create an address where the house number, postcode and country already exists |
| AddressNotFoundException | An attempt has been made to use the Id for an address that does not exist |
| DroneExistsException | An attempt has been made to create a drone where a drone with the serial number and model already exists |
| DroneNotFoundException | An attempt has been made to use the Id for a drone that does not exist |
| LocationExistsException | An attempt has been made to create a location where a location with the specified name already exists |
| LocationNotFoundException | An attempt has been made to use the Id for a location that does not exist |
| ManufacturerExistsException | An attempt has been made to create a manufacturer where a manufacturer with the specified name already exists |
| ManufacturerNotFoundException | An attempt has been made to use the Id for a manufacturer that does not exist |
| ModelExistsException | An attempt has been made to create a model where a model with the name and manufacturer already exists |
| ModelNotFoundException | An attempt has been made to use the Id for a model that does not exist |
| OperatorExistsException | An attempt has been made to create an operator where an operator with the specified first names and surname already exists at the specified address |
| OperatorNotFoundException | An attempt has been made to use the Id for an operator that does not exist |
| PropertyExistsException | An attempt has been made to create a named property where a property with the specified name already exists |
| UserExistsException | An attempt has been made to create a user where a user with the specified name already exists |
| UserNotFoundException | An attempt has been made to use a user name or Id for a user that does not exist |
| ValueExistsException | An attempt has been made to create a second value for a single-instance named property where  a value already exists on the flight |
