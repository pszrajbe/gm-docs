# VertexAngle (DashLine) Property

### Description

The **VertexAngle (DashLine)** property specifies an angle to be used to
determine whether a sequence break should occur at an interior vertex or
not.

### DataType

Double

### Remarks

The value is given in degrees. If the value is 0, then every vertex (not
including the beginning and ending vertex) will define a sequence break.
If greater than 0, then the angle of the bend in the line must be
greater than or equal to the specified angle for a sequence break to
occur. The position along the sequence where a vertex sequence break can
occur is defined by the VertexPosition property. The "bend" is defined
by the vertex created between lines A and D and the angle of the bend is
defined by C.
