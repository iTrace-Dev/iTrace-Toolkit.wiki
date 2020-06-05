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