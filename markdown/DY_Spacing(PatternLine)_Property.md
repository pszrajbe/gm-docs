# Spacing (PatternLine) Property

### Description

The **Spacing (PatternLine)** property specifies the distance between
the points generated using the positioning property
*gmgroPositionRepeatWithSpacing*. Because the repeating points are
placed between fixed locations, the spacing is also applied to the
beginning fixed location for placing the first repeating symbol. Since
the spacing relates to the point locations, the distance or spacing
between them does not take into account the size of the point style that
is placed at the point locations. The Behavior Type is Constant or
Dynamic, the Node Location is Leaf node, the Animation is Standard and
Ramped, and the default value is 0.0.

### DataType

Double

### Remarks

The distance is in paper or device units, depending on the value of the
**UnitType** property. The **Spacing** property is only used when the
*gmgroPositionRepeatWithSpacing* value is included in the **Position**
property. This property is internally adjusted to an appropriate value
if the value given causes the next symbol to be placed exactly on top of
the previous symbol.

For 3D styles, this property is not supported and will be ignored.
