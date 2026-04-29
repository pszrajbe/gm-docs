# LRSBeginMarkerFieldName Property

### Description

The **LRSBeginMarkerFieldName** property gets or sets the name of the
begin Marker field that is stored in the LRS recordset.

### Syntax

object.**LRSBeginMarkerFieldName**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write String

### Remarks

If the **EventReferenceType** is *gmnMarkerOffsetEvents* and the
**MarkerType** is *gmnInternalMarkers*, the **LRSBeginMarkerFieldName**
property is required before the **OutputRecordset** can be referenced.
This field can be of type string, short integer, or long integer.
