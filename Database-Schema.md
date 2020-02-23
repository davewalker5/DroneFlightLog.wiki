## Database Diagram

![Drone Flight Log Database Diagram](https://raw.githubusercontent.com/davewalker5/DroneFlightLogDb/master/images/database-diagram.png "Known Flight")

Conceptually, the schema is broken down into the following sections:

| Section | Contents
| --- | --- |
| Drone Information | The drones and associated models and manufacturers held in the log |
| Location Information | The named locations for logged flights |
| Operator Information | Details of oeprators and their addresses |
| Flight Properties | The set of named properties that can be recorded about logged flights |
| Flight Information | The containing "Flight" and its associated property values |
| Security Implementation | Registered users for use in authentication via the [associated REST API](https://github.com/davewalker5/DroneFlightLogDb/wiki/REST-API) |

## Drone Information

Each drone is associated with with a named model that, in turn, is associated with a named manufacturer. Multiple drones may be associated with a single model and multiple models may be associated with a single manufacturer:

|  Table | Description |
| --- | --- |
| Manufacturers | Named manufacturer details |
| Models | Named models, each associated with a manufacturer |
| Drones | Named drones, each associated with a model |

## Location Information

Flights take place at a named location. Multiple flights may be associated with a single location:

|  Table | Description |
| --- | --- |
| Locations | Named location details |

## Operator Information

Named operators are associated with an address. Multiple operators may be associated with a single address:

|  Table | Description |
| --- | --- |
| Addresses | Address details |
| Operators | Named operators, optionally with operator and flyer registration  details |

## Flight Properties

Each flight may have a number of named properties recorded in the log. Examples might be average wind speed, wind gust speed, temperature and so on:

|  Table | Description |
| --- | --- |
| FlightProperties | Named flight property details |

The "DataType" column specifies the type of data stored against the property and its value maps onto one of the named constants in  the FlightPropertyDataType enumeration:

| DataType Value | Named Constant |
| --- | --- |
| 0 | String |
| 1 | Date |
| 2 | Number |

Numbers are retrieved as C# Decimal values.

The "IsSingleInstance" column controls whether a given flight can have only one value for a property or may have multiple values for the same property. The business logic enforces this constraint as required.

## Flight Information

Each flight is associated with a drone, a location and an operator and has one or more associated named property values:

|  Table | Description |
| --- | --- |
| Flight | The flight record |
| FlightPropertyValues | Property values for the flight |

The  "Start" and "End" columns on the flight record hold the date and time the flight started and completed, respectively.

## Security Implementation

The registered users for the application are held in the FlightLogUsers table. The contents of the table are used to authenticate users via the [associated REST API](https://github.com/davewalker5/DroneFlightLogDb/wiki/REST-API).