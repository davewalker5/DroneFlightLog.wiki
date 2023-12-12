## About

DroneFlightLog implements a SQL-based drone flight log boook. An ASP.NET WebAPI provides access to the business logic and data access layer while an ASP.NET MVC UI provides the user interface.

The logbook allows for storage and maintenance of the following data:

- Operator details
- Drones, models and manufacturers
- Flights, flight locations and flight properties

## Flight Properties

The available flight properties can be customised to suit using the data maintenance options in the UI.

Typically, they will include drone status properties, for example battery charge levels, and weather conditions, for example:

- Wind speed (minimum, maximum and gust)
- Temperature
- Barometrics pressure
