# ExportToGMLService

The [ExportToGMLService]{style="font-weight: bold;"} object allows the
user to export geometry and attribute data from one or more input
recordsets to GML 2.x and GML 3.x format. The recordset data is written
to a GML stream.

[Typelib: ]{style="font-weight: bold;"}ExGMLSrv   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToGMLService

+------------------------------------------+-------------------+-------+
| Properties:                              |                   |       |
+------------------------------------------+-------------------+-------+
| AreaGeometryMode                         | Integer           | r/w   |
+------------------------------------------+-------------------+-------+
| BoundedByPerFeatureMember                | Boolean           | r/w   |
+------------------------------------------+-------------------+-------+
| CoordinatePositionMode                   | Integer           | r/w   |
+------------------------------------------+-------------------+-------+
| GMLBaseSchemasLocationAttribute          | String            | r/w   |
+------------------------------------------+-------------------+-------+
| GMLVersion                               | Integer           | r/w   |
+------------------------------------------+-------------------+-------+
| InputRecordsets                          | Variant           | r/w   |
+------------------------------------------+-------------------+-------+
| LinearGeometryMode                       | Integer           | r/w   |
+------------------------------------------+-------------------+-------+
| MaxFeatures                              | Long              | r/w   |
+------------------------------------------+-------------------+-------+
| OutputDataTarget                         | Variant           | r/w   |
+------------------------------------------+-------------------+-------+
| OutputGeometryDimension                  | Integer           | r/w   |
+------------------------------------------+-------------------+-------+
| OutputSchemaTarget                       | Variant           | r/w   |
+------------------------------------------+-------------------+-------+
| PreserveInputFieldSequence               | Boolean           | r/w   |
+------------------------------------------+-------------------+-------+
| SchemaLocationAttribute                  | String            | r/w   |
+------------------------------------------+-------------------+-------+
| SRSNameAttribute                         | String            | r/w   |
+------------------------------------------+-------------------+-------+
| SwapCoordOrder                           | Boolean           | r/w   |
+------------------------------------------+-------------------+-------+
| XMLNamespaceAttribute                    | String            | r/w   |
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
|                                   | \[in/out\] VARIANT_BOOL \*pvb     |
|                                   | CancelRemainingRecords            |
+-----------------------------------+-----------------------------------+
