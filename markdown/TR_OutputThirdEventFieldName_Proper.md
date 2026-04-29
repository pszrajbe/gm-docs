# OutputEventThirdFieldName Property

### Description

The **OutputEventThirdFieldName** property gets or sets the name of an
output field in the OutputRecordset.

### Syntax

object.**OutputEventThirdFieldName**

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
**OutputEventReferenceType**, the **OutputEventThirdFieldName** will be
the name of a field, as shown in the tables below:

When **EventType** = *gmnPointEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventThirdFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: Not used.\
*gmnCoordinateEvents*: Not used.\
*gmnDurationEvents*: Not used.

When **EventType** = *gmnLinearEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventThirdFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: End Marker, type is the same as the LRS Marker
field type which only can be of type string, short integer, or long
integer.\
*gmnCoordinateEvents*: End X/End Latitude, numeric/string type.\
*gmnDurationEvents*: Not used.
