# MarkerNameFieldName Property

### Description

The **MarkerNameFieldName** property gets or sets the name of the field
that contains the Marker names in the Marker recordset.

### Syntax

object.**MarkerNameFieldName**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write String

### Remarks

When the **MarkerType** is set to External Measure Marker, this property
is required before the **LocationByPoint/LocationByMarkerOffset**
methods can be called. This field can be of type string, short integer,
or long integer.
