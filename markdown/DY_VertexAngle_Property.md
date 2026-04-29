# VertexAngle Property

### Description

The **VertexAngle** property specifies an angle to be used in
conjunction with the **Position** property\'s attribute of
*gmgroPositionAtInteriorVertex* to determine whether or not a point is
placed at an interior vertex. The Behavior Type is Constant or Dynamic,
the Node Location is Leaf node, the Animation is Standard and Ramped,
and the default value is 0.0.

### DataType

Double

### Remarks

The value is given in degrees. If the value is 0, every vertex (not
including the beginning and ending vertex) has a point created at its
node. If greater than 0, the angle of the bend in the line must be
greater than or equal to the specified angle for a point to be created
at the vertex. The point is rotated based on the bisector of the angle
between the two lines.

For 3D styles, this property is not supported and will be ignored.
