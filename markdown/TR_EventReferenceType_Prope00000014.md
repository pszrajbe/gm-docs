# EventReferenceType Property

### Description

The **EventReferenceType** property gets or sets the linear referencing
type of the input Event recordset.

### Syntax

object.**EventReferenceType**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write Long Integer

### Remarks

This property is optional. *gmnMeasureEvents* is the default value. The
following constants may be used for this property:

- *gmnMeasureEvents* = 1
- *gmnMarkerOffsetEvents* = 2
- *gmnCoordinateEvents* = 3
- *gmnDurationEvents* = 5
