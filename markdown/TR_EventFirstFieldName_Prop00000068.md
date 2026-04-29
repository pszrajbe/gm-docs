# EventFirstFieldName Property

### Description

The **EventFirstFieldName** property gets or sets the name of the first
Event field in the EventRecordset.

### Syntax

object.**EventFirstFieldName**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write String

### Remarks

The **EventFirstFieldName** property is required before the
**OutputRecordset** can be referenced. According to the values of
**EventType** and **EventReferenceType**, the **EventFirstFieldName**
will be the name of a field, as shown in the tables below:

When **EventType** = *gmnPointEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventFirstFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Event Measure, numeric type.\
*gmnMarkerOffsetEvents*: Marker, string type.\
*gmnCoordinateEvents*: X/Longitude, numeric/string type.\
*gmnDurationEvents*: Event Measure, numeric type.\

When **EventType** = *gmnLinearEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventFirstFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Start Measure, numeric type.\
*gmnMarkerOffsetEvents*: Begin Marker, string type.\
*gmnCoordinateEvents*: Begin X/ Begin Longitude, numeric/string type.\
*gmnDurationEvents*: Start Measure, numeric type.\
