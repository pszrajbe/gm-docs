# AdjustSpacing Property

### Description

The **AdjustSpacing** property specifies whether the
*gmgroPositionRepeatWithSpacing* placement of points along the line is
adjusted so that the points are evenly spaced between the fixed points
(taking into account the inset values, which also serve as fixed
points). The Behavior Type is Constant or Dynamic, the Node Location is
Leaf node, the Animation is Standard, and the default value is False.

### DataType

Boolean

### Remarks

The property is only applicable when used in conjunction with the
**Position** property\'s mask value of *gmgroPositionRepeatWithSpacing*.

For 3D styles, this property is not supported and will be ignored.
