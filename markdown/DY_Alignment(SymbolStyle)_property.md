# Alignment (SymbolStyle) Property

### Description

The **Alignment (SymbolStyle)** property specifies a nine-point
alignment for the object being rendered. The Behavior Type is Constant
or Dynamic, the Node Location is Leaf node, the Animation is Standard,
and the default value is *gmgroAlignmentCenterCenter.*

### DataType

Long

### Remarks

If no value is given for the alignment or if the value is 0, the
symbol\'s origin is used as the point of alignment.

The alignment values are:

- *gmgroAlignmentOrigin* = 0 - Origin of symbol\
- *gmgroAlignmentTopLeft* = 1 - Top Left\
- *gmgroAlignmentTopCenter* = 2 - Top Center\
- *gmgroAlignmentTopRight* = 3 - Top Right\
- *gmgroAlignmentCenterLeft* = 4 - Center Left\
- *gmgroAlignmentCenterCenter* = 5 - Center Center\
- *gmgroAlignmentCenterRight* = 6 - Center Right\
- *gmgroAlignmentBottomLeft* = 7 - Bottom Left\
- *gmgroAlignmentBottomCenter* = 8 - Bottom Center\
- *gmgroAlignmentBottomRight* = 9 - Bottom Right

This property is supported when used for either 2D or 3D styles (for
both 2D and 3D objects).
