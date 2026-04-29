# EventMeasureUnit Property

### Description

The **EventMeasureUnit** property gets or sets the unit of the Events.
This unit is used for the BeginMeasure and EndMeasure fields when the
**EventReferenceType** is *gmnMeasureEvents*. This unit is only used for
the BeginMeasure field when the **EventReferenceType** is
*gmnDurationEvents*.

### Syntax

object.**EventMeasureUnit**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write String

### Remarks

The **EventMeasureUnit** is required before the **OutputRecordset** can
be referenced. The unit will be in the EventCoordinateSystem if the
**EventReferenceType** is *gmnCoordinateEvents*.
