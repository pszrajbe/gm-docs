# PointOffset\[0...N-1\] Property

### Description

The **PointOffset\[0...N-1\]** property specifies a linear offset
distance to the right or left of the linear geometry (interior or
exterior for a boundary) for placing of points.

### DataType

Double

### Remarks

A negative value for the offset means the offset is applied to the left
side of the line, determined by its digitized order. A positive value
for the offset means the offset is applied to the right side of the
line. For boundaries the offset is applied to the interior of the
boundary if negative and to the exterior of the boundary if positive.
The distance is in paper or device units depending on the value of the
UnitType property. Note that this offset is calculated in conjunction
with the point so that the point is placed along the original geometry
and then it is offset to the new location.
