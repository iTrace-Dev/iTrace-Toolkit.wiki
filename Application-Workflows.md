Diagrams generated with [https://www.websequencediagrams.com/](https://www.websequencediagrams.com/)
## XML Data Import
[[/images/workflows/import_core_plugin_xml.png|Import Core and Plugin XML]]
```
title Import Core and Plugin XML
actor User
User->Qt UI: Select Core XML
Qt UI->+Data Handler: Open and Process Core Data
Data Handler->Database: Import Core Data
Data Handler->Database: Commit Data to Database
Data Handler->-Qt UI: Display Data Storage Status
User->Qt UI: Select Plugin XML
Qt UI->+Data Handler: Open and Process Plugin Data
Data Handler->Database: Associate Plugin Context with Core Data
Data Handler->Database: Commit Data to Database
Data Handler->-Qt UI: Display Data Storage Status
```

## Data Querying
[[/images/workflows/query_data.png|Query Data]]
```
title Query Data
actor User
User->+Qt UI: Define data subset
Qt UI->Data Handler: Query composition
Data Handler->+Database: Apply database query
Database->Data Handler: Query Results
Data Handler->Qt UI: Return Query Results
Qt UI->Qt UI: Populate UI with Query Data Handler
```

Data Querying Options:
* Session
* Participant
* Task

## Fixation Filtering
[[/images/workflows/fixation_filtering.png|Fixation Filtering]]
```
title Fixation Filtering
actor User
User->+Qt UI: Define data subset
Qt UI->+Data Handler: Query composition
Data Handler->+Database: Apply database query
Database->-Data Handler: Query Results
Data Handler->-Qt UI: Return Query Results
Qt UI->-Qt UI: Populate UI with Query Data Handler

User->Qt UI: Configure Fixation Filter
Qt UI->Fixation:Apply Fixation
Fixation->Data Handler: Calculate Fixations
Data Handler->Database: Write Fixations
```