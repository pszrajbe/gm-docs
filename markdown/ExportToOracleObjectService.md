# ExportToOracleObjectService

The [ExportToOracleObjectService]{style="font-weight: bold;"} object
allows the user to export feature class geometry and attribute data from
any read/write or read-only warehouse connection to a set of ASCII files
which can then be bulk loaded into an Oracle Object database using
SQL\*Loader. The service generates appropriate statements in the output
ASCII files for creating the necessary metadata to use the database with
GeoMedia applications.

[Typelib: ]{style="font-weight: bold;"}ExOOSrv1   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToOracleObjectService

  ------------------------- ----------- -----
  Properties:                            
  Export10gPointFormat      Boolean     r/w
  InputRecordset            Recordset   r/w
  OutputFileName            String      r/w
  OutputGeometryDimension   Integer     r/w
  ------------------------- ----------- -----

 

+---------------------------------------------------------+---+
| Methods:                                                |   |
+---------------------------------------------------------+---+
| Execute                                                 |   |
+---------------------------------------------------------+---+
| GetPicklistTableNames                                   |   |
+---------------------------------------------------------+---+

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long                       |
|                                   | NumberOfRecordsProcessed\         |
|                                   | {in/out\] VARIANT_BOOL \*pvb      |
|                                   | CancelRemainingRecords            |
+-----------------------------------+-----------------------------------+

 
