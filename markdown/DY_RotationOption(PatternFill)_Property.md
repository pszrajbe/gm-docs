# RotationOption (PatternFill) Property

### Description

The **RotationOption (PatternFill)** property specifies one of two
options for how the pattern fill of an area geometry will be rotated.
The pattern fill is the grid on which the point styles are placed. The
Behavior Type is Constant or Dynamic, the Node Location is Leaf node,
the Animation is Standard, and the default value is
*gmgroApplyAllRotations*.

### DataType

Long

### Remarks

Two items affect the grid rotation of the pattern fill. The first is the
map rotation, and the second is the style rotation. In all cases, the
style rotation is applied; the map rotation, however, may not be
applied. The available options are as follows:

- *gmgroIgnoreMapRotation* = 2 - Only apply the style rotation. Do not
  apply the map rotation.\
- *gmgroApplyAllRotations* = 3 - Apply all rotations.

The enums are a subset of those available in the point style objects.

For 3D styles, this property is not supported and will be ignored.
