# ExportToGeoRSSService

The [ExportToGeoRSSService]{style="font-weight: bold;"} object provides
GeoMedia-based applications with the ability to export input recordsets
into RSS with GeoRSS GML elements. You can export geometry and attribute
data from one or more input GRecordsets into RSS with GeoRSS GML 3.1.1
format. The [ExportToGeoRSSService]{style="font-weight: bold;"} object
lets you write RSS with GeoRSS GML to a file or any other custom object
that supports persistence.

[Typelib: ]{style="font-weight: bold;"}ExportToGeoRSSService   [ProgID:
]{style="font-weight: bold;"}GeoMedia.ExportToGeoRSSService

+------------------------------------------+-------------------+-------+
| Properties:                              |                   |       |
+------------------------------------------+-------------------+-------+
| ChannelDescription                       | String            | r/w   |
+------------------------------------------+-------------------+-------+
| ChannelLink                              | String            | r/w   |
+------------------------------------------+-------------------+-------+
| ChannelTitle                             | String            | r/w   |
+------------------------------------------+-------------------+-------+
| InputRecordsets                          | Variant           | r/w   |
+------------------------------------------+-------------------+-------+
| MaxFeatures                              | Long              | r/w   |
+------------------------------------------+-------------------+-------+
| OutputDataTarget                         | Variant           | r/w   |
+------------------------------------------+-------------------+-------+
| OutputGeometryDimension                  | Integer           | r/w   |
+------------------------------------------+-------------------+-------+
| SRSNameAttribute                         | String            | r/w   |
+------------------------------------------+-------------------+-------+
| SwapCoordOrder                           | Boolean           | r/w   |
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
