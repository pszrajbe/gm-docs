# EventSecondFieldName Property

### Description

The **EventSecondFieldName** property gets or sets the name of the
second Event field in the EventRecordset.

### Syntax

object.**EventSecondFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **EventSecondFieldName** is required in some cases before the
**OutputRecordset** can be referenced. According to the values of
**EventType** and **EventReferenceType**, the **EventSecondFieldName**
will be the name of a field, as shown in the tables below:

When **EventType** = *gmnPointEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventSecondFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: Offset, numeric type.\
*gmnCoordinateEvents*: Y/ Latitude, numeric/string type.\
*gmnDurationEvents*: Not used.

When **EventType** = *gmnLinearEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventSecondFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: End Measure, numeric type.\
*gmnMarkerOffsetEvents*: Begin Offset, numeric type.\
*gmnCoordinateEvents*: Begin Y/ Begin Latitude, numeric/string type.\
*gmnDurationEvents*: Duration, numeric type.
