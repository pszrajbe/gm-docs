# OutputMarkerOffsets Property

### Description

The **OutputMarkerOffsets** property gets an array of distance values
that are offsets from a known Marker as a result of calling the
**LocationByPoint** method.

### Syntax

object.**OutputMarkerOffsets**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read-Only Array of Doubles

### Remarks

Populated by the service when the **LocationByPoint** method is called,
except that it will be null unless the **MarkerType** is Internal
Markers or External Markers. The unit of this value will be determined
by the **MarkerMeasureUnit** property. The number of offset values is
equal to the count of **OutputPoints**.
