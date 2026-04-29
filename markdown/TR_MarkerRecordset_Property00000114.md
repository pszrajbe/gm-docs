# MarkerRecordset Property

### Description

The **MarkerRecordset** property specifies the recordset containing the
explicit Marker information that is needed for performing Event
Conversion.

### Syntax

object.**MarkerRecordset**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write GRecordset object

### Remarks

If the **EventReferenceType** is *gmnMarkerOffsetEvents* and the
**MarkerType** is *gmnExternalMeasureMarkers*, the **MarkerRecordset**
is required before the **OutputRecordset** can be referenced.
