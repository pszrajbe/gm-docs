# RotationOption (SymbolStyle) Property

### Description

The **RotationOption (SymbolStyle)** property specifies one of 7 options
for how the rotation of a point style is applied to an object. The
Behavior Type is Constant or Dynamic, the Node Location is Leaf node,
the Animation is Standard, and the default value is
*gmgroApplyAllRotations*.

### DataType

Long

### Remarks

There are 3 locations in the system to which rotation applies: a map
rotation, a geometry orientation, and a style rotation. In all cases,
the style rotation is applied; the other options, however, may not be
applied. The available options are as follows:

- *gmgroIgnoreGeometryOrientationAndMapRotation* = 0 - Only apply the
  style rotation; no geometry orientation or map rotation is applied.
- *gmgroIgnoreGeometryOrientation* = 1 - Only apply style and map
  rotation. Do not apply the geometry orientation.
- *gmgroIgnoreMapRotation* = 2 - Only apply style and geometry
  orientation. Do not apply the map rotation.\
- *gmgroApplyAllRotations* = 3 - Apply all rotations.
- *gmgroIgnoreGeometryOrientationAndAlwaysKeepUpright* = 5 - Only apply
  style and map rotation, but rotate the point style by 180 degrees if
  the map rotation is greater than 90 and less than 270, or is less than
  -90 and greater than -270.
- *gmgroIgnoreMapRotationAndAlwaysKeepUpright* = 6 - Only apply style
  and geometry orientation, but rotate the point style by 180 degrees if
  the geometry orientation is greater than 90 and less than 270, or is
  less than -90 and greater than -270.
- *gmgroAlwaysKeepUpright* = 7 - Apply all rotations, but rotate the
  point style by 180 degrees if the sum of the map rotation and geometry
  orientation is greater than 90 and less than 270, or is less than -90
  and greater than -270.

For 3D styles, this property is only supported when the **3DObject**
property is an empty string and the **Orientation** property is set to
*gmgroOrientationFlat*.
