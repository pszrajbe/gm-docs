# EventFourthFieldName Property

### Description

The **EventFourthFieldName** property gets or sets the name of the
fourth Event field in the EventRecordset.

### Syntax

object.**EventFourthFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **EventFourthFieldName** is required in some cases before the
**OutputRecordset** can be referenced. According to the values of
**EventType** and **EventReferenceType**, the **EventFourthFieldName**
will be the name of a field, as shown in the tables below:

When **EventType** = *gmnPointEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventFourthFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: Not used.\
*gmnCoordinateEvents*: Not used.\
*gmnDurationEvents*: Not used.\

When **EventType** = *gmnLinearEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventFourthFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: End Offset, numeric type.\
*gmnCoordinateEvents*: End Y/ End Latitude, numeric/string type.\
*gmnDurationEvents*: Not used.\
