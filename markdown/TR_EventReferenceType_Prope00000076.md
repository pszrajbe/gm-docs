# EventReferenceType Property

### Description

The **EventReferenceType** property gets or sets the linear referencing
type of input events.

### Syntax

object.**EventReferenceType**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write Long Integer

### Remarks

The **EventReferenceType** property is required before the
**OutputRecordset** can be referenced. The following constants may be
used for this property:

- *gmnMeasureEvents* = 1
- *gmnMarkerOffsetEvents* = 2
- *gmnCoordinateEvents* = 3
- *gmnDurationEvents* = 5

The *gmnMeasureEvents* is the default value.
