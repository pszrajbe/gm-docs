# LRSEndMarkerFieldName Property

### Description

The **LRSEndMarkerFieldName** property gets or sets the name of the end
Marker field that is stored in the LRSRecordset.

### Syntax

object.**LRSEndMarkerFieldName**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write String

### Remarks

When the **MarkerType** is Internal Marker, this property is required
before the **LocationByPoint/LocationByMarkerOffset** methods can be
called. This field can be of type string, short integer, or long
integer.
