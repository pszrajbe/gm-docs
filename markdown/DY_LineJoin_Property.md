# LineJoin Property

### Description

The **LineJoin** property specifies how to render the intersection of
two line segments within a linear feature. The Behavior Type is Constant
or Dynamic, the Node Location is Leaf node, the Animation is Standard,
and the default value is *gmgroLineJoinRound*.

### DataType

Long

### Remarks

The **LineJoin** enumeration specifies how to join two lines that are
drawn by the same pen and whose ends meet. At the intersection of the
two line ends, a line join makes the join look more continuous.

The following constants are available:

- *gmgroLineJoinMiter* = 0
- *gmgroLineJoinBevel* = 1
- *gmgroLineJoinRound* = 2

The miter length is the distance from the intersection of the line walls
on the inside of the join to the intersection of the line walls outside
of the join. The miter length can be large when the angle between two
lines is small. The miter limit is the maximum allowed ratio of miter
length to stroke width. The ratio value is 10.0.

When using *gmgroLineJoinMiter* and the actual ratio exceeds the miter
limit, the corner is clipped perpendicular to the miter at a distance
from the inner corner that is the product of the miter limit and the pen
width.

![](miter.gif){vspace="0" hspace="0" border="0"}

When using *gmgroLineJoinBevel*, the line walls on the inside of the
join meet, and a joining line is drawn between the line walls on the
outside of the join.

![](bevel.gif){vspace="0" hspace="0" border="0"}

For 3D styles, this property is not supported and will be ignored.
