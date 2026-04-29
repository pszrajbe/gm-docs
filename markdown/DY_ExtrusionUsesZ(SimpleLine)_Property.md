# ExtrusionUsesZ (SimpleLine) Property

### Description

The **ExtrusionUsesZ (SimpleLine)** property sets or gets whether the
existing geometry Z value(s) should be used as the extrusion height for
a given feature style definition (when the **ExtrusionHeight** property
\<\> 0). The Behavior Type is Constant or Dynamic, the Node Location is
Leaf node, the Animation is None, and the default value is False.

### DataType

Boolean

### Remarks

For 2½ D area geometries, an average of the Z values is used to
calculate the extrusion height value. For an area collection, the
average for each area in the collection is independently calculated. The
unit for geometry Z values is specified in the vertical storage unit
property of the associated coordinate system.

This property is only used for boundary styles and when the value of
**LineBoundaryOptions** is *gmgroLineBoundaryOptionsExtrude*. For 2D
styles, this property is not supported and will be ignored.
