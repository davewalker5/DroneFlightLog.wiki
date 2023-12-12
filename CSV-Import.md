## Format

- The following illustrates the format required for import of flight log records from CSV files:

```
Drone,Location,Operator,Start Date,Start Time,End Date,End Time,Wind Speed Minimum,Wind Speed Maximum,Wind Gust Speed,Temperature Minimum,Temperature Maximum,Battery Id,Battery Charge Maximum,Battery Charge Minimum,Landings,Barometric Pressure
Harry,Rye Farm Meadows,OP-WCTJBKR,01-Dec-2019,11:00,01-Dec-2019,11:08,,,,4,4,HS165-001,100,50,2,
TELLO-5915EC,Indoors,OP-WCTJBKR,03-Dec-2019,16:36,03-Dec-2019,16:45,,,,20.5,20.5,RT-001,100,15,3,
```

- Core fields are:
  - Drone
  - Location
  - Operator
  - Start Date in DD-MMM-YYYY format
  - Start Time specified using the 24-hour clock in HH:MM format
  - End Date
  - End Time
- Core fields must appear in the order shown
- Column names are configurable via the importer application settings file (see below)
- The remaining fields are for customisable flight properties (see the sections on "Database" and "Docker and Docker Compose")
  - They can be presented in any order
  - The column name must match the property name

## Import Flight Logs Using the Command Line Tool

- The import tool is in the DroneFlightLog.Importer project
- To use it, first configure the column names for the core fields, as described in the "Application Configuration File" section
- Then, import the CSV file using the following command line:

```bash
dotnet run -- <flights.csv>
```

- Where "flights.csv" is the path to the file containing the flight logs in CSV format, as described above
- Note that the following data must already be present in the database for the import to work:
  - Drones
  - Operators
  - Locations
  - Flight properties
- The data is appended to any existing data in the database
