# EventSnapTolerance Property

### Description

The **EventSnapTolerance** property gets or sets the tolerance value
that will be used to snap Coordinate Events to the LRS geometry.

### Syntax

object.**EventSnapTolerance**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write Double

### Remarks

If **EventReferenceType** is *gmnCoordinateEvents*, the
**EventSnapTolerance** is required before the **OutputRecordset** can be
referenced. The **LRSMeasureUnit** property is used to determine the
unit of the **EventSnapTolerance**.
