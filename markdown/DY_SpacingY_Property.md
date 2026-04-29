# SpacingY Property

### Description

The **SpacingY** property specifies a distance in the Y direction for
how the symbols are spaced. The spacing is from the origin of one symbol
to the origin of next symbol. The distance is applied before map
rotation. The Behavior Type is Constant or Dynamic, the Node Location is
Leaf node, the Animation is Standard and Ramped, and the default value
is 0.0

### DataType

Double

### Remarks

The distance is in paper or device units, depending on the value of the
**UnitType** property. This property is internally adjusted to an
appropriate value if the value given causes the next symbol to be placed
exactly on top of the previous symbol.

For 3D styles, this property is not supported and will be ignored.
