## Overview

- The GUI is an ASP.NET MVC web site
- It provides:
  - Single-page entry of new flight records
  - The ability to search for flights using the following criteria:
    - Operator
    - Drone
    - Location
    - Date
  - Maintenance of all the core data types associated with the logbook
- The GUI uses the associated web service to access the data

## Login

- On browsing to the application, the login dialog is displayed, prompting for a username and password
- This authenticates with the web service, so a valid login in the local database is required
- Instructions on adding a user to the database are given in the "Database" section of the Wiki
