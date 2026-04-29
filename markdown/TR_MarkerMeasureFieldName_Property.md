# MarkerMeasureFieldName Property

### Description

The **MarkerMeasureFieldName** property gets or sets the field name of
the measure attribute for markers stored in the MarkerRecordset.

### Syntax

object.**MarkerMeasureFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

If the **EventReferenceType** is *gmnMarkerOffsetEvents* and the
**MarkerType** is *gmnExternalMeasureMarkers*, the
**MarkerMeasureFieldName** property is required before the
**OutputRecordset** can be referenced. This field can be of type short
integer, long integer, float, or double. It can also be of type string
if the string represents a numeric value and can be converted directly
to a numeric value.
