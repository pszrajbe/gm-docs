# MarkerOffsetReadoutType Property

### Description

The **MarkerOffsetReadoutType** property can have one of two values:
measure offset from the nearest Marker, or measure offset from the
previous Marker in the sequence.

### Syntax

object.**MarkerOffsetReadoutType**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write Long

### Remarks

This property is used with Internal and External Markers, but not with
Nodes. The following constants may be used for this property:

- *gmnPositiveOrNegativeOffset* = 1
- *gmnPositiveOffsetOnly* = 2
