# PointStyle (PatternLine) Property

### Description

The **PointStyle (PatternLine)** property specifies a point style
definition object that is used to create a point style to place along
the linear feature at the determined point locations. The Behavior Type
is Constant or Dynamic, the Node Location is Leaf node, the Animation is
Standard, and the default value is NULL.

### DataType

**StyleDefinition**

### Remarks

This property is required and has no default value.

For 3D styles, this property is not supported and will be ignored.
However, the first defined point style will be used to derive the color
property.
