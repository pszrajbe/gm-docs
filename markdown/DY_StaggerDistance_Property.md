# StaggerDistance Property

### Description

The **StaggerDistance** property specifies a staggering distance between
a row or column, depending on the **StaggerDirection** setting. For
example, if the **StaggerDirection** setting is
*gmgroStaggerDirectionX*, the **StaggerDistance** property offsets the
next row from the previous row by the specified stagger distance. The
distance is applied before map rotation. The Behavior Type is Constant
or Dynamic, the Node Location is Leaf node, the Animation is Standard
and Ramped, and the default value is 0.0.

### DataType

Double

### Remarks

The distance is in paper or device units, depending on the value of the
**UnitType** property. The distance can be positive or negative.

For 3D styles, this property is not supported and will be ignored.
