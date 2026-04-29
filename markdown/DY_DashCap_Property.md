# DashCap Property

### Description

The **DashCap** property specifies a dash cap that is added to the start
and end of a dash, excluding the caps that get added at the beginning
and end of a linear feature. The Behavior Type is Constant or Dynamic,
the Node Location is Leaf node, the Animation is Standard, and the
default value is **gmgroDashCapFlat**.

### DataType

Long

### Remarks

The **DashCap** property specifies the type of graphic shape to use at
the end of a dash. The cap can be flat, circular, or triangular.

The following constants are available:

- *gmgroDashCapFlat* = 0 - Specifies a square cap that squares off both
  ends of each dash.
- *gmgroDashCapRound* = 2 - Specifies a circular cap that rounds off
  both ends of each dash.
- *gmgroDashCapTriangle* = 3 - Specifies a triangular cap that points
  both ends of each dash.

For 3D styles, this property is not supported and will be ignored.
