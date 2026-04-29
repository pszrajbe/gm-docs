# ScaleBarLineWidth Property

### Description

The **ScaleBarLineWidth** property specifies the width in millimeters of
the lines for the rectangle for scale bars that use the block style and
specifies the width of the lines and ticks for scale bars that use the
ruler style.

### Syntax

object.**ScaleBarLineWidth**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Double

### Remarks

This property sets the width in millimeters of the line work for the
rectangle for scale bars that use the block style and specifies the
width of the line and ticks for scale bars that use the ruler style. It
does not affect the centerline for scale bars with a display type of
*gmsbSingleBlockCenterline.*

This property replaces the former **BarLineWidth** property.

For both new instances and when reading older versions of the scale bar
from persistence, the default for this property is .35278 mm, or 1 pt.
