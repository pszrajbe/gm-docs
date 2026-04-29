# StartCap Property

### Description

The **StartCap** property specifies a linear cap that is added to the
start of each linear feature. The Behavior Type is Constant or Dynamic,
the Node Location is Leaf node, the Animation is Standard, and the
default value is *gmgroLineCapRound*.

### DataType

Long or **StyleDefinition**

### Remarks

The **StartCap** property specifies the type of graphic shape to use at
the beginning of a line. The cap can be a square, circle, triangle,
diamond, or arrowhead. The line caps can also be visual aids to mark the
end points of a line by creating visible anchors centered at the end
points.

The following constants are available:

- *gmgroLineCapFlat* = 0 - Specifies that the line ends at the last
  point, and the end is squared off.
- *gmgroLineCapSquare* = 1 - Specifies a square cap. The center of the
  square is the last point in the line. The height and width of the
  square are the line width.
- *gmgroLineCapRound* = 2 - Specifies a circular cap. The center of the
  circle is the last point in the line. The diameter of the circle is
  the line width.
- *gmgroLineCapTriangle* = 3 - Specifies a triangular cap. The base of
  the triangle is the last point in the line. The base of the triangle
  is the line width.
- *gmgroLineCapNoCap* = 0x10 - Specifies that the line ends are not
  anchored. All line caps override the dash cap setting except this one,
  which allows the dash cap setting to appear at the end points of a
  line.
- *gmgroLineCapSquareAnchor* = 0x11 - Specifies that the line ends are
  anchored with a square. The center of the square is the last point in
  the line. The square is wider than the line.
- *gmgroLineCapRoundAnchor* = 0x12 - Specifies that the line ends are
  anchored with a circle. The center of the circle is at the last point
  in the line. The circle is wider than the line.
- *gmgroLineCapDiamondAnchor* = 0x13 - Specifies that the line ends are
  anchored with a diamond (a square turned at 45 degrees). The center of
  the diamond is at the last point in the line. The diamond is wider
  than the line.
- *gmgroLineCapArrowAnchor* = 0x14 - Specifies that the line ends are
  anchored with arrowheads. The arrowhead point is located at the last
  point in the line. The arrowhead is wider than the line.

For 3D styles, this property is not supported and will be ignored.
