# EventCoordSystem Property

### Description

The **EventCoordSystem** gets and sets the Coordinate System of the
Event recordset. It is only used when the **EventReferenceType** is set
to *gmnCoordinateEvents*.

### Syntax

object.**EventCoordSystem**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write DGMCoordSystem object

### Remarks

If **EventReferenceType** is *gmnCoordinateEvents*, the
**EventCoordSystem** is required before the **OutputRecordset** can be
referenced.
