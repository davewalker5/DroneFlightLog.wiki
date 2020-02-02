## About the Drone Flight Log Database

The flight log database implementation makes use of Entity Framework Core.

The DroneFlightLog.Data namespace includes the entities, interface definitions and business logic for reading and writing drone flight data. The business logic includes a "factory" class that is the sole entry point  for applications wishing to use the business logic, exposing and co-ordinating the other business logic classes that are only visible internally.

Separate DroneFlightLog.Data._DBMS_ namespaces contain implementations of the database context and associated context factory for each supported DBMS.