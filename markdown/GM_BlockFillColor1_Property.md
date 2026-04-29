# BlockFillColor1 Property

### Description

The **BlockFillColor1** property sets or gets the color for the odd
numbered alternating interval blocks. The color is specified by the RGB
function (red, green, and blue color intensities) or by the color\'s
long value.

### Syntax

object.**BlockFillColor1**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Long

### Remarks

The **BlockFillColor1** property is only applicable if the
**DisplayStyle** property is set to 0 (scale bar) or 2 (for double
GMScaleBar \-- 2 rows of blocks). If the **DisplayStyle** property is
set to 1 (ruler), the **BlockFillColor1** property is ignored.
