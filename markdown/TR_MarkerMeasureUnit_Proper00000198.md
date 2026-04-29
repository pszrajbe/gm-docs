# MarkerMeasureUnit Property

### Description

The **MarkerMeasureUnit** property gets or sets the units for the value
in the **MarkerMeasureFieldName**.

### Syntax

object.**MarkerMeasureUnit**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write String

### Remarks

When the **MarkerType** is set to External Measure Marker, this property
is required before the **LocationByPoint/LocationByMarkerOffset**
methods can be called.
