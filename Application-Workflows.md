## Creating a Database
Toolkit stores all work done inside of a SQLite database, the schema of which can be found [https://github.com/iTrace-Dev/iTrace-Toolkit/wiki/Entity-Relationship-Diagram-for-Post-Processing-Database](here).

To start, select the "Create Database" button. If you have a database from a previous session made, you can also choose "Open Database".

We recommend installing a tool to help look through the data stored in the database. Our recommendation is [https://sqlitebrowser.org/](DB Brownser for SQLite).

## Importing Core and Plugin Data
Toolkit requires iTrace Core and associated iTrace IDE Plugin data to perform its calculations. Toolkit provides two ways to import this data:
### Folder Import
This is the recommended way to import data into Toolkit. Select "Import Data from Folder" and then select the folder that houses your Core and Plugin data. This option will automatically loop through the folder, find all valid data files, and import them if it finds a matching pair.
### File Import
Care must be taken if using this method to import Data into Toolkit. Select "Import from XML" and select the individual file you want to import. If an individual file is imported, make sure to also import the corresponding Plugin/Core file.
[[/images/workflows/xml_import.png|Imported Data]]
Each session contained within the imported data will be displayed in a checkbox list. For future tasks, each session can be checked/unchecked to include/exclude the session from future calculations.

**NOTE:** It is generally recommended to only import sessions recorded on the same code base.

## Mapping Tokens
Before mapping the tokens to the Plugin data, a srcML Archive File is needed. srcML is an XML format for source code that can provide positional data, and is required to map Plugin data to the appropriate source code token.
srcML can be downloaded and installed from [https://www.srcml.org/](here). To generate the srcML Archive file, open up your terminal, navigate to the source code that the session(s) were recorded on, and execute the following command:
```
srcml --archive --position [input_files] -o [output_file]
```
After this file has been made, select the "Map Tokens" button. This will bring up a small window. On this window, select the "Browse for srcML Archive" button and choose the srcML Archive File you created earlier. Finally, select "Identify Tokens". The checkbox can be selected if token mapping has already been performed and you would like to overwrite with new data.
This step of the process usually takes a while to complete. The speed is dependant on the size of the srcML Archive file and how many sessions you are evaluating.

Checking the database now will show that the ide_plugin data should have token and syntactic context information filled out.

**NOTE:** This process can only be performed on sessions that involved source code which srcML is able to work with. See the [https://www.srcml.org/documentation.html](srcML Documentation page) for more information.

## Generating Fixations
Generating fixations can happen before mapping tokens to the plugin data, but it is generally recommended to generate fixations afterwards. Otherwise, the fixations will not have token or syntactic context information provided.

To generate the fixations, the first step is to select the "Fixation Settings" button. This will greet you with a screen that has a drop-down menu and various setting boxes. The drop-down menu allows switching between which fixation generation algorithm you would like to use. The additional boxes allow you to fine tune the algorithms for various uses.
Information on each algorithm can be found below:
[https://link.springer.com/article/10.3758/BF03207917](Basic Algorithm)
[https://link.springer.com/article/10.3758/s13428-016-0738-9](IDT and IVT Algorithms)

Fixations can be generated multiple times, and with different settings. Each fixation is mapped to a fixation_run value, allowing multiple batches of fixations to be generated at once.

## Fixation Querying
After fixations have been generated, Toolkit offers the ability to sort through the fixations and select specific subsets of them. To query the fixations, select the "Query Fixations" button. The page that appears contains many different input values, each of which is detailed below:

[[/images/workflows/fixation_query.png|Query Page]]

* Fixation Target
	* Which files to look for. Use commas to separate multiple files, and leave empty to search all files.
* Token Type
	* Which tokens to look for. Use commas to separate multiple tokens, and leave empty to search for all tokens.
* Duration
	* How long the fixation lasted for. Can set both the minimum and maximum acceptable value. Set maxmimum to -1 to have no maximum.
* Source File Line
	* The line number that the fixation was looking at. Can set both the minimum and maximum acceptable value. Set maxmimum to -1 to have no maximum.
* Source File Column
	* The column number that the fixation was looking at. Can set both the minimum and maximum acceptable value. Set maxmimum to -1 to have no maximum.
* Pupil Diameters
	* The recorded size of the user's left and right pupils. Values can range between 0 and 3.5, but other maximums and minimums can be set. The chain button toggles the lock of the left and right sliders.
* Output File Type
	* The desired type of output format.

The remaining buttons are explained below:
* Export Current Settings
	* Exports the currently selected query settings into a .sql file, runnable on any Toolkit database.
* Load SQL File and Filter
	* Loads a .sql file and queries the database with the command within. Exports the queried data into the file format specified in the Output File Type box.
* Close
	* Exits back to the main Toolkit screen
* Filter
	* Filters the fixations within the database using the currently selected settings. Exports the queried data into the file format specified in the Output File type box.

All query outputs are placed into the same directory as the executable. This is planned to be chanaged in the future.

This is not the only way to query data from the database. Because we use SQLite format, any other program can be made to run queries and analysis on a Toolkit Database - Toolkit offers some tools to help narrow the focus of datasets for convenience, but is not required.

## Log File
Toolkit generates a log file on launch that prints information about your session. This file is contained within the executable's directory. In the event of a crash, please report the crash alongside the log file.

## Current Issues
Toolkit will occasionally crash unexpectedly. This crash has not been observed to corrupt any data within the database. If Toolkit crashes in the middle of some calculation, simply relaunch Toolkit, open the same database, and perfrom the same calculation again. If this crashes again, send a bug report alongside the log file.
