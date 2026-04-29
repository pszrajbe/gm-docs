# MarkerRecordset Property

### Description

The **MarkerRecordset** property specifies the recordset containing
Marker information.

### Syntax

object.**MarkerRecordset**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write GRecordset object

### Remarks

When the **MarkerType** is set to External Measure Marker, the
**MarkerRecordset** is required before the
**LocationByPoint/LocationByMarkerOffset** methods can be called.
