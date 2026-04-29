# LRSEndMeasureFieldName Property

### Description

The **LRSEndMeasureFieldName** property gets or sets the name of a field
in the LRSRecordset that contains the end measure or duration of the LRS
feature.

### Syntax

object.**LRSEndMeasureFieldName**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write String

### Remarks

This property is required before the
**LocationByPoint/LocationByMeasure/LocationByMarkerOffset** method can
be called. This field can be of type short integer, long integer, float,
or double number. The end measure must be greater than the begin
measure. When **LRSType** is *gmnLRSDuration*, there is no such
requirement.
