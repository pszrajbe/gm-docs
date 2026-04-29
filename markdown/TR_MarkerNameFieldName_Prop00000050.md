# MarkerNameFieldName Property

### Description

The **MarkerNameFieldName** property gets or sets the name of the field
that contains the Marker names in the MarkerRecordset.

### Syntax

object.**MarkerNameFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

If the **EventReferenceType** is *gmnMarkerOffsetEvents* and the
**MarkerType** is *gmnExternalMeasureMarkers*, the
**MarkerNameFieldName** property is required before the
**OutputRecordset** can be referenced. This field can be of type string,
short integer, or long integer.
