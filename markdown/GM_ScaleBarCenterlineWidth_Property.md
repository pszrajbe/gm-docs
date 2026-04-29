# ScaleBarCenterlineWidth Property

### Description

The **ScaleBarCenterlineWidth** property specifies the width in
millimeters of the centerline for a scale bar with a display style of
*gmsbSingleBlockCenterline*.

### Syntax

object.**ScaleBarCenterlineWidth**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Double

### Remarks

For a scale bar with a display style of *gmsbSingleBlockCenterline*, the
centerline inside the block is often a different width than that of the
outside of the block. This property lets you control the centerline
width separately from the block line width.

For both new instances and when reading older versions of the scale bar
from persistence, the default value for this property is .35278 mm, or 1
pt.
