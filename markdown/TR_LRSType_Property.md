# LRSType Property

### Description

The **LRSType** property gets or sets the LRS type of the input LRS
features.

### Syntax

object.**LRSType**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write Long Integer

### Remarks

Specifying the **LRSType** property is required before referencing the
**OutputRecordset**. The following constants may be used for this
property (default value is *gmnLRSMeasure*):

- *gmnLRSMeasure* = 1
- *gmnLRSDuration* = 2
