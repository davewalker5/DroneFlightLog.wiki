## Prerequisites

You will need .NET Core 3.1.101 installed to build the Drone Flight Log Database. Instructions for downloading and installing are on the .NET website:

[https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)

This documentation demonstrates use of the .NET command line, rather than an IDE, for building, testing and running the API and test applications.

## Building the Database Logic

- Clone or download a copy of the [DroneFlightLogDb](https://github.com/davewalker5/DroneFlightLogDb) repository
- Open a terminal window, change to the "src" folder of your working copy
- Run the following:

```
dotnet build DroneFlightLogDb.sln
```

## Running the Database Logic Unit Tests

To run the unit tests, open a terminal window, change to the "src" folder of your working copy of the [DroneFlightLogDb](https://github.com/davewalker5/DroneFlightLogDb) repository and run the following:

```
dotnet test DroneFlightLogDb.sln
```

## Building the REST API

- Clone or download a copy of the [DroneFlightLog.Api](https://github.com/davewalker5/DroneFlightLog.Api) repository
- Refer to the [REST API](https://github.com/davewalker5/DroneFlightLogDb/wiki/REST-API) page for instructions on configuring and building the  service
