# EventAlternateUnit Property

### Description

The **EventAlternateUnit** property gets or sets the unit of Event
duration (length) when the **EventReferenceType** is set to
*gmnDurationsEvents*.

### Syntax

object.**EventAlternateUnit**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

If the **EventReferenceType** property is *gmnDurationEvents*, the
**EventAlternateUnit** property is required before the
**OutputRecordset** can be referenced.
