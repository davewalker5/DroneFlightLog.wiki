## Prerequisites

You will need .NET Core 3.0 and .NET Core 3.1.101 installed to build the Drone Flight Log Database. Instructions for downloading and installing are on the .NET website:

[https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)

This documentation demonstrates use of the .NET command line, rather than an IDE, for building, testing and running the API and test applications.

## Building the Projects

To build the database code, open a terminal window, change to the "src" folder of your working copy and run the following:

```
dotnet build DroneFlightLogDb.sln
```

## Running the Unit Tests

To run the unit tests, open a terminal window, change to the "src" folder of your working copy and run the following:

```
dotnet test DroneFlightLogDb.sln
```
