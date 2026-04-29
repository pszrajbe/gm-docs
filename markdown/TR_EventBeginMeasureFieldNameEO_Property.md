# EventBeginMeasureFieldName Property

### Description

The **EventBeginMeasureFieldName** property gets or sets the name of an
event begin measure field in the **EventRecordset**.

### Syntax

object.**EventBeginMeasureFieldName**

### Elements

**object**

Required. The **LRSEventOccurrencePipe** object.

### DataType

Read-Write String

### Remarks

The **EventBeginMeasureFieldName** property is required before the
**OutputRecordset** can be referenced. According to the value of
**EventType**, the **EventBeginMeasureFieldName** property is the name
of a field, as below:

- If the events are of point type, the property should be set to a field
  containing measure values.
- If the events are of linear type, the property should be set to a
  field containing begin measure values.
