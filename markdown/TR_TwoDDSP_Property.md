# TwoD Property

### Description

The **TwoD** property gets or sets the value that determines whether
geometric measurements are two-dimensional (coordinate heights are
ignored) or three-dimensional (coordinate heights are used).

### Syntax

object.**TwoD**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read-Write Boolean

### Remarks

If the **TwoD** property is False, the coordinate height value is
considered for all length-based computations within the pipe. If the
**TwoD** property is True, the Z coordinate is ignored.

The default value is True, and the property is optional.
