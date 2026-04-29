# OutputEventSecondFieldName Property

### Description

The **OutputEventSecondFieldName** property gets or sets the name of an
output field in the OutputRecordset.

### Syntax

object.**OutputEventSecondFieldName**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write String

### Remarks

When **OutputEventReferenceType** is *gmnCoordinateEvents*, the field's
unit comes from **OutputCoordSystem**; otherwise, the field's unit comes
from LRS.

According to the values of **EventType** and
**OutputEventReferenceType**, the **OutputEventSecondFieldName** will be
the name of a field as shown in the tables below:

When **EventType**=*gmnPointEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventSecondFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: Offset, numeric type.\
*gmnCoordinateEvents*: Y/Latitude, numeric/string type.\
*gmnDurationEvents*: Not used.

When **EventType**=*gmnLinearEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventSecondFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: End Measure, numeric type.\
*gmnMarkerOffsetEvents*: Begin Offset, numeric type.\
*gmnCoordinateEvents*: Begin Y/Begin Latitude, numeric/string type.\
*gmnDurationEvents*: Duration, numeric type.
