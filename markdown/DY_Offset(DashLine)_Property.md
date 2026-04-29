# Offset (DashLine) Property

### Description

The **Offset (DashLine)** property specifies a linear offset distance to
the right or to the left of the linear geometry. The default value is
0.0.

### DataType

Double

### Remarks

A negative value for the offset means that the offset is applied to the
left side of the line, as determined by its digitized order. A positive
value for the offset means the offset is applied to the right side of
the line. For boundaries, the offset is applied to the interior of the
boundary if negative and to the exterior of the boundary if positive.
The distance is in paper or device units, depending on the value of the
**UnitType** property.
