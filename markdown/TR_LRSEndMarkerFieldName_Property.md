# LRSEndMarkerFieldName Property

### Description

The **LRSEndMarkerFieldName** property gets or sets the name of the end
Marker field that is stored in the LRSRecordset.

### Syntax

object.**LRSEndMarkerFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

If the **EventReferenceType** is *gmnMarkerOffsetEvents* and
**MarkerType** is *gmnInternalMarkers*, the **LRSEndMarkerFieldName**
property might be needed before the **OutputRecordset** can be
referenced. This field can be of type string, short integer, or long
integer.
