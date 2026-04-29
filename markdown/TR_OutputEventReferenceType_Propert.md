# OutputEventReferenceType Property

### Description

The **OutputEventReferenceType** property gets or sets event referencing
type of the output events.

### Syntax

object.**OutputEventReferenceType**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write Long Integer

### Remarks

The **OutputEventReferenceType** property is required before the
**OutputRecordset** can be referenced. The following constants may be
used for this property:

- *gmnMeasureEvents* = 1
- *gmnMarkerOffsetEvents* = 2
- *gmnCoordinateEvents* = 3
- *gmnDurationEvents* = 5

The default value is *gmnMeasureEvents*.
