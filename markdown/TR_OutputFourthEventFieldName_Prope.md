# OutputEventFourthFieldName Property

### Description

The **OutputEventFourthFieldName** property gets or sets the name of an
output field in the **OutputRecordset**.

### Syntax

object.**OutputEventFourthFieldName**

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
**OutputEventReferenceType**, the **OutputEventFourthFieldName** will be
the name of a field, as shown in the tables below:

When **EventType** = *gmnPointEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventFourthFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: Not used.\
*gmnCoordinateEvents*: Not used.\
*gmnDurationEvents*: Not used.

When **EventType** = *gmnLinearEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventFourthFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: End Offset, numeric type.\
*gmnCoordinateEvents*: End Y/End Latitude, numeric/string type.\
*gmnDurationEvents*: Not used.
