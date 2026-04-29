# ExportToSQLServerService

The [ExportToSQLServerService]{style="font-weight: bold;"} object allows
the user to export feature class geometry and attribute data from any
read/write or read-only warehouse connection to a set of ASCII files
which can then be bulk loaded into an SQL Server database using the SQL
Server bulk loading application (BCP). The service generates appropriate
statements in the output ASCII files for creating the necessary metadata
required to use the database with GeoMedia applications.

[Typelib: ]{style="font-weight: bold;"}ExSQLSrv   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToSQLServerService

+-------------------------------+------------------+-------------------+
| Properties:                   |                  |                   |
+-------------------------------+------------------+-------------------+
| InputRecordset                | GRecordset       | r/w               |
+-------------------------------+------------------+-------------------+
| OutputFileName                | String           | r/w               |
+-------------------------------+------------------+-------------------+
| GeometryExportFormat          | LONG             | r/w               |
+-------------------------------+------------------+-------------------+
| NativeSRID                    | LONG             | r/w               |
+-------------------------------+------------------+-------------------+
| NativeStorageType             | LONG             | r/w               |
+-------------------------------+------------------+-------------------+

 

  ----------------------- ---------------------------------------------------
  Methods:                 
  Execute                   
  GetPicklistTableNames   \[out\]VARIANT\* vPicklistNames, \[in\]BOOL clear
  ----------------------- ---------------------------------------------------

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long                       |
|                                   | NumberOfRecordsProcessed\         |
|                                   | {in/out\] VARIANT_BOOL \*pvb      |
|                                   | CancelRemainingRecords            |
+-----------------------------------+-----------------------------------+
