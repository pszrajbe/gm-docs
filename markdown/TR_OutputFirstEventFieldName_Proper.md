# OutputEventFirstFieldName Property

### Description

The **OutputEventFirstFieldName** property gets or sets the name of an
output field in the OutputRecordset.

### Syntax

object.**OutputEventFirstFieldName**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write String

### Remarks

The **OutputEventFirstFieldName** is required before the
**OutputRecordset** can be referenced. When **OutputEventReferenceType**
is *gmnCoordinateEvents*, the field's unit comes from
**OutputCoordSystem**; otherwise, the field's unit comes from LRS.

According to the values of **EventType** and
**OutputEventReferenceType**, the **OutputEventFirstFieldName** will be
the name of a field, as shown in the tables below:

When **EventType** = *gmnPointEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventFirstFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Measure, numeric type.\
*gmnMarkerOffsetEvents*: Marker, type is the same as the LRS Marker
field type which only can be of type string, short integer, or long
integer.\
*gmnCoordinateEvents*: X/Longitude, numeric/string type.\
*gmnDurationEvents*: Measure, numeric type.

When **EventType** = *gmnLinearEvents*, and\
if **OutputEventReferenceType** is the value on the left (below),
**OutputEventFirstFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Start Measure, numeric type.\
*gmnMarkerOffsetEvents*: Begin Marker, type is the same as the LRS
Marker field type which only can be of type string, short integer, or
long integer.\
*gmnCoordinateEvents*: Begin X/Begin Longitude, numeric/string type.\
*gmnDurationEvents*: Start Measure, numeric type.
