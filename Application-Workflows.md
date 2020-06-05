Diagrams generated with [https://www.websequencediagrams.com/](https://www.websequencediagrams.com/)
## XML Data Import
[[/images/workflows/import_xml.png|Import XML]]
```
title Import XML
actor User
User->Qt UI: Select XML
Qt UI->Data Handler: Determine XML Type (Core/Plugin)
Data Handler->Database: Import XML Data
Data Handler->Database: Commit Data Handler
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