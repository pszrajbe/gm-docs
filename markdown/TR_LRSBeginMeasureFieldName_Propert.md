# LRSBeginMeasureFieldName Property

### Description

The **LRSBeginMeasureFieldName** property gets or sets the name of a
field in the LRSRecordset that contains the start length of the LRS
feature.

### Syntax

object.**LRSBeginMeasureFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The **LRSBeginMeasureFieldName** property is required before the
**OutputRecordset** can be referenced. This field can be of type short
integer, long integer, float, or double number.

The begin measure must be smaller than the end measure. When **LRSType**
is *gmnLRSDuration*, there is no such requirement.
