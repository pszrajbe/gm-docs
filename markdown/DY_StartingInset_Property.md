# StartingInset Property

### Description

The **StartingInset** property specifies the starting inset from the
beginning of the linear feature for placing the first point. The
Behavior Type is Constant or Dynamic, the Node Location is Leaf node,
the Animation is Standard and Ramped, and the default value is 0.0.

### DataType

Double

### Remarks

The distance is in paper or device units, depending on the value of the
**UnitType** property. This property can affect all positioning rules,
but its main purpose is to define the first location at which a point
can be placed from the beginning of the line. It mainly affects the
*gmgroPositionRepeatWithSpacing* and *gmgroPositionAtStart* positioning
rules.

For 3D styles, this property is not supported and will be ignored.
