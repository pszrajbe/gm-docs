# ExportToMapInfoService

The [ExportToMapInfoService]{style="font-weight: bold;"} object allows
the user to export feature class geometry and attribute data from any
read/write or read only warehouse connection to a set of ASCII files
(MIF and MID) that can be imported into MapInfo tables using the Import
command from a MapInfo application.

[Typelib: ]{style="font-weight: bold;"}ExportToMapInfo   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToMapInfoService

+------------------------------------------+-------------------+-------+
| Properties:                              |                   |       |
+------------------------------------------+-------------------+-------+
| InputGeometryFieldName                   | String            | r/w   |
+------------------------------------------+-------------------+-------+
| InputRecordset                           | GRecordset        | r/w   |
+------------------------------------------+-------------------+-------+
| OutputCoordSystemDescription             | String            | r/w   |
+------------------------------------------+-------------------+-------+
| OutputFileName                           | String            | r/w   |
+------------------------------------------+-------------------+-------+

 

+---------------------------------------------------------+---+
| Methods:                                                |   |
+---------------------------------------------------------+---+
| Execute                                                 |   |
+---------------------------------------------------------+---+

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long                       |
|                                   | NumberOfRecordsProcessed\         |
|                                   | {in/out\] VARIANT_BOOL \*pvb      |
|                                   | CancelRemainingRecords            |
+-----------------------------------+-----------------------------------+
