# EventCoordSystem Property

### Description

The **EventCoordSystem** property gets and sets the Coordinate System of
the Event recordset. It is only used when the **EventReferenceType**
property is set to *gmnCoordinateEvents*.

### Syntax

object.**EventCoordSystem**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write DGMCoordSystem object

### Remarks

If the **EventReferenceType** property is *gmnCoordinateEvents*, the
**EventCoordSystem** property is required before the **OutputRecordset**
can be referenced.
