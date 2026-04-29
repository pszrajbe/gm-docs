# ExtrusionHeight (SimpleLine) Property

### Description

The **ExtrusionHeight (SimpleLine)** property specifies the height of
the feature extrusion to be applied to features based on style
definition. The Behavior Type is Constant or Dynamic, the Node Location
is Leaf node, the Animation is None, and the default value is 0 (denotes
default use of standard geometry -- no extrusion).

### DataType

Double

### Remarks

The **ExtrusionHeight** property is stored in meters.

This property is only used for boundary styles, when the value of
**LineBoundaryOptions** is *gmgroLineBoundaryOptionsExtrude*, when the
**ExtrusionUsesZ** value is False and when **ExtrusionHeight** \<\> 0.
For 2D styles, this property is not supported and will be ignored.
