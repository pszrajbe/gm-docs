# MarkerRecordset Property

### Description

The **MarkerRecordset** property specifies the recordset containing the
explicit marker information that is needed for performing dynamic
segmentation.

### Syntax

object.**MarkerRecordset**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write GRecordset Object

### Remarks

If the **EventReferenceType** is *gmnMarkerOffsetEvents* and the
**MarkerType** is *gmnExternalMeasureMarkers*, the **MarkerRecordset**
is required before the **OutputRecordset** can be referenced.
