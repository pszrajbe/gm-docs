# EventEndMeasureFieldName Property

### Description

The **EventEndMeasureFieldName** property gets or sets the name of an
event end measure field in the **EventRecordset**.

### Syntax

object.**EventEndMeasureFieldName**

### Elements

**object**

Required. The **LRSEventOccurrencePipe** object.

### DataType

Read-Write String

### Remarks

The **EventEndMeasureFieldName** property is required before the
**OutputRecordset** can be referenced. According to the value of
**EventType**, the **EventEndMeasureFieldName** property is the name of
a field, as below:

- If the events are of point type, this property is not used.
- If the events are of linear type, this property should be set to a
  field containing end measure values.
