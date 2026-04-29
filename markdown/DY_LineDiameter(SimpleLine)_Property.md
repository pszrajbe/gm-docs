# LineDiameter (SimpleLine) Property

### Description

The **LineDiameter (SimpleLine)** property specifies a diameter to be
used when creating 3D linear features (for example, a cylinder as a 3D
object). The Behavior Type is Constant or Dynamic, the Node Location is
Leaf node, the Animation is None, and the default value is 0.0 (denotes
default use of standard linear geometry).

### DataType

Double

### Remarks

The **LineDiameter** property is stored in meters.

This property is only used for line styles, when the value of
**LineBoundaryOptions** is *gmgroLineBoundaryOptionsUseLineDiameter* and
is ignored when the value is 0. The value is always positive. For 2D
styles, this property is not supported and will be ignored.
