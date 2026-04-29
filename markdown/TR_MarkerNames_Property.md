# OutputMarkerNames Property

### Description

The **OutputMarkerNames** property gets an array of strings as a result
of calling the **LocationByPoint** method. Each string contains the
MarkerName of the marker from which the marker offset is measured.

### Syntax

object.**OutputMarkerNames**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read-Only Variant

### Remarks

Populated by the service when the **LocationByPoint** method is called.
The **OutputMarkerNames** value is only set by the service when the
**MarkerType** is Internal or External Markers.
