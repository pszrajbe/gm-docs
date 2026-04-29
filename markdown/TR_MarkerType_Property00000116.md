# MarkerType Property

### Description

The **MarkerType** property gets or sets the type of Marker model that
was used by the Marker recordset.

### Syntax

object.**MarkerType**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write Long Integer

### Remarks

This property is optional. The default value is *gmnNoMarkers*. The
following constants may be used for this property in this pipe:

- *gmnNoMarkers* = 1
- *gmnInternalMarkers* = 2
- *gmnExternalMeasureMarkers* = 4
