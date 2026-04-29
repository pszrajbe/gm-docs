# MarkerMeasureFieldName Property

### Description

The **MarkerMeasureFieldName** property gets or sets the field name of
the measure attribute for the Marker recordset.

### Syntax

object.**MarkerMeasureFieldName**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write String

### Remarks

When the **MarkerType** is set to External Measure Marker, this property
is required before the **LocationByPoint/LocationByMarkerOffset**
methods can be called. This field can be of type short integer, long
integer, float, or double. It can also be of type string if the string
represents a numeric value and can be converted directly to a numeric
value.
