# LRSMeasureUnit Property

### Description

The **LRSMeasureUnit** property gets or sets the linear unit of measure
for the data in the **LRSBeginMeasureFieldName** and
**LRSEndMeasureFieldName** fields. The possible values come from the
**GetUnitName** method of the **UnitsOfMeasure** object.

### Syntax

object.**LRSMeasureUnit**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **LRSMeasureUnit** property is required before the
**OutputRecordset** can be referenced. Even when the **LRSType** is
*gmnLRSDuration*, this unit is used for both measure fields in the
LRSRecordset.
