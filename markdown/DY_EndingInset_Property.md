# EndingInset Property

### Description

The **EndingInset** property specifies an inset from the end of the line
that represents the last possible location for placing a point. No
points are placed beyond the ending inset. The Behavior Type is Constant
or Dynamic, the Node Location is Leaf node, the Animation is Standard
and Ramped, and the default value is 0.0

### DataType

Double

### Remarks

The distance is in paper or device units, depending on the value of the
**UnitType** property. This property can affect all positioning rules,
but its main purpose is to define the last location at which a point can
be placed relative to the end of the linear feature. It mainly affects
the *gmgroPositionRepeatWithSpacing* and *gmgroPositionAtEnd*
positioning rules.

For 3D styles, this property is not supported and will be ignored.
