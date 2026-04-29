# SRSNameAttribute Property

### Description

The **SRSNameAttribute** property contains the *srsName* for output
geometries, and is required. No validation is performed on this string
value. The format should be a valid SRS name, such as \"EPSG:xxxxx\",
where xxxxx represents a positive integer.

### Syntax

object.**SRSNameAttribute**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write String

### Remarks

This property must be set before the **Execute** method can be called.

The *srsName* attribute is an attribute of every geometry element in the
output GML file. It contains a string which identifies the spatial
reference system.
