# EventMeasureUnit Property

### Description

The **EventMeasureUnit** property gets or sets the linear unit of the
Events. This unit is not used for the Duration field when the
**EventReferenceType** is *gmnDurationEvents*.

### Syntax

object.**EventMeasureUnit**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **EventMeasureUnit** property is required before the
**OutputRecordset** can be referenced for all Event Reference Types
except Coordinate Events. If the **EventReferenceType** is
*gmnCoordinateEvents*, the unit will be in the
**EventCoordinateSystem**.
