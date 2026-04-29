# EventThirdFieldName Property

### Description

The **EventThirdFieldName** property gets or sets the name of the third
Event field in the EventRecordset.

### Syntax

object.**EventThirdFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **EventThirdFieldName** is required in some cases before the
**OutputRecordset** can be referenced. According to the values of
**EventType** and **EventReferenceType**, the **EventThirdFieldName**
will be the name of a field, as shown in the tables below:

When **EventType** = *gmnPointEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventThirdFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: Not used.\
*gmnCoordinateEvents*: Not used.\
*gmnDurationEvents*: Not used.

When **EventType** = *gmnLinearEvents*, and\
if **EventReferenceType** is the value on the left (below),
**EventThirdFieldName** is the name of the field on the right:\
*gmnMeasureEvents*: Not used.\
*gmnMarkerOffsetEvents*: End Marker, string type.\
*gmnCoordinateEvents*: End X/ End Longitude, numeric/string type.\
*gmnDurationEvents*: Not used.
