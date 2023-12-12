- The Drone Flight Log REST API and command line import and management tools use similar application files, with common settings as indicated below

| Section           | Key                 | Applies To | Purpose                                                                         |
| ----------------- | ------------------- | ---------- | ------------------------------------------------------------------------------- |
| AppSettings       | DroneColumnName     | Importer   | Name of the column containing the drone name in imported CSV files              |
| AppSettings       | LocationColumnName  | Importer   | Name of the column containing the location name in imported CSV files           |
| AppSettings       | OperatorColumnName  | Importer   | Name of the column containing the operator ID in imported CSV files             |
| AppSettings       | StartDateColumnName | Importer   | Name of the column containing the start date for a flight in imported CSV files |
| AppSettings       | StartTimeColumnName | Importer   | Name of the column containing the start time for a flight in imported CSV files |
| AppSettings       | EndDateColumnName   | Importer   | Name of the column containing the end date for a flight in imported CSV files   |
| AppSettings       | EndTimeColumnName   | Importer   | Name of the column containing the end time for a flight in imported CSV files   |
| ConnectionStrings | DroneLogDb          | All        | SQLite connection string for the database                                       |
