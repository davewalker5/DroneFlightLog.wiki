## About the Drone Flight Log Database

DroneFlightLogDb implements the entities and business logic for an SQL-based drone flight logbook, providing facilities for recording and querying the following data:

* Operator details
* Drones, models and manufacturers
* Flights, flight locations and flight properties
* A ([separate](https://github.com/davewalker5/DroneFlightLog.Api)) REST API for accessing and making changes to the data

It supports the following database types:

| Type | Purpose |
| --- | --- |
| In Memory | In-memory database for transient storage and targetted at unit testing |
| SQLite | Permanent storage in a SQLite database |

## Trello

*  [Drone Flight Log on Trello](https://trello.com/b/AUdXWEIg)
