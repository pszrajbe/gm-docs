# UnitType Property

### Description

The **UnitType** property specifies how the style property values are
interpreted (as paper values or as device values). The Behavior Type is
Constant, the Node Location is Leaf node, the Animation is none, and the
default value is *gmgroUnitTypeNonscalingPaper*. This property is used
by CustomRenderers.

### DataType

Long

### Remarks

The constant can be one of the following values:

- *gmgroUnitTypeScalingPaper* = 1 - The scaling paper constant indicates
  that all style properties that are unit based are considered to be
  paper units and are scaled based on changes to the map display scale.
- *gmgroUnitTypeNonscalingPaper* = 3 - The nonscaling paper constant
  indicates that all style properties that are unit based are considered
  to be paper units, and they are constant in size no matter what the
  map display scale is.

The units for paper values are HiMetric, which is 0.01 millimeters. The
device units are in pixels.

This property is supported when used for either 2D or 3D styles.
