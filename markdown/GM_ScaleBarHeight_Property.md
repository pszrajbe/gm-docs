# ScaleBarHeight Property

### Description

The **ScaleBarHeight** property specifies the height in millimeters of
the bar or of the ruler for a scale bar.

### Syntax

object.**ScaleBarHeight**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Double

### Remarks

This property defines the height of the bar for scale bars that use a
block style and the height of the major interval ticks for scale bars
that use a ruler style.

This property replaces the former **BarHeight** property.

For new instances of the scale bar, the default value for this property
is 2.11667 mm, or 6 points.

When versions of the scale bar prior to 5.2 are read from persistence,
the value of the former **BarHeight** property is converted from points
and is assigned as the default.
