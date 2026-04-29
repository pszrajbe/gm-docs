# Offset(SimpleLine) Property

### Description

The **Offset (SimpleLine)** property specifies a linear offset distance
to the right or left of the linear geometry. The Behavior Type is
Constant or Dynamic, the Node Location is Leaf node, the Animation is
Standard and Ramped, and the default value is 0.0.

### DataType

Double

### Remarks

A negative value for the offset means that the offset is applied to the
left side of the line, as determined by its digitized order. A positive
value for the offset means that the offset is applied to the right side
of the line. For boundaries, the offset is applied to the interior of
the boundary if the value is negative, or to the exterior of the
boundary if the value is positive. The distance is in paper or device
units, depending on the value of the **UnitType** property.

For 3D styles, this property is not supported and will be ignored.
