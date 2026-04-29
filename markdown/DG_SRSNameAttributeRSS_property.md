# SRSNameAttribute Property

### Description

The **SRSNameAttribute** property outputs the GeoRSS GML data.

### Syntax

**object.SRSNameAttribute** = "EPSG:4326"

### Elements

**object**

Required. The **ExportToGeoRSSService** object.

### DataType

Read-Write String

### Remarks

Required. Contains the **srsName** for output geometries. No validation
is performed on this string value. The **srsName** for the coordinate
system must be provided to the service as a string, for example,
'EPSG:xxxx' where xxxx is any positive integer in the form of the
**SRSNameAttribute** property, which is written as the attribute value
of the **srsName** for all of the geometries.
