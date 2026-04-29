# OutputCoordSystem Property

### Description

The **OutputCoordSystem** property gets and sets the Coordinate System
of the output recordset. It is only used when the
**OutputEventReferenceType** is set to *gmnCoordinateEvents*.

### Syntax

object.**OutputCoordSystem**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write DGMCoordSystem object

### Remarks

If **OutputEventReferenceType** is *gmnCoordinateEvents*, the
**OutputCoordSystem** is required before the **OutputRecordset** can be
referenced.
