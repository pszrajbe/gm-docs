# FillMode Property

### Description

The **FillMode** property specifies how the point style is represented
along the edge of a boundary. The Behavior Type is Constant or Dynamic,
the Node Location is Leaf node, the Animation is Standard, and the
default value is *gmgroFillModeClipped*.

### DataType

Long

### Remarks

The possible values for the property are as follows:

- *gmgroFillModeClipped* = 0 - Specifies that the point style that fills
  the area is clipped along the boundary.
- *gmgroFillModeOverlap* = 1 - Specifies that the point style that fills
  the area overhangs the boundary if the origin of the point style is on
  the boundary or is in the interior of the boundary.
- *gmgroFillModeInside* = 2 - Specifies that the point style that fills
  the area is not displayed if any portion of the MBR of the symbol
  intersects the boundary.

For 3D styles, this property is not supported and will be ignored.
