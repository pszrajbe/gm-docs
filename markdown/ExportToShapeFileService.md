# ExportToShapeFileService

The [ExportToShapeFileService]{style="font-weight: bold;"} object allows
the user to export feature class geometry and attribute data from any
read/write or read-only warehouse connection to ESRI ArcView shape file
format. The selected feature class will be written to a shape file in
the directory specified by the user. The service allows the user to
create a new shape file or append to an existing one.

[Typelib: ]{style="font-weight: bold;"}ExAVSrv   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToShapefileService

  ------------------------- ------------ -----
  Properties:                             
  Append                    Boolean      r/w
  InputGeometryFieldName    String       r/w
  InputRecordset            GRecordset   r/w
  OutputFileName            String       r/w
  OutputGeometryDimension   Long         r/w
  OutputGeometrySubType     Long         r/w
  TextEncoding              Long         r/w
  IntegerWidth              Integer      r/w
  LongWidth                 Integer      r/w
  SingleWidth               Integer      r/w
  DoubleWidth               Integer      r/w
  ExportPointAsPointShape   Boolean      r/w
  PreserveOrientation       Boolean      r/w
  ------------------------- ------------ -----

 

+-----------------------------------------------------+---+
| [Methods:]{style="font-weight: bold;"}              |   |
+-----------------------------------------------------+---+
| Execute                                             |   |
+-----------------------------------------------------+---+

 

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| RecordProcessed                   | \[in\] Long                       |
|                                   | NumberOfRecordsProcessed\         |
|                                   | {in/out\] VARIANT_BOOL \*pvb      |
|                                   | CancelRemainingRecords            |
+-----------------------------------+-----------------------------------+
