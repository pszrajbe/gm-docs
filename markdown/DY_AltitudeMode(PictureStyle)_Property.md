# AltitudeMode (PictureStyle) Property

### Description

The **AltitudeMode (PictureStyle)** property specifies how to apply the
altitude when drawing features with a terrain surface in a 3D map
window. The Behavior Type is Constant or Dynamic, the Node Location is
Leaf node, the Animation is None, and the default value is
*gmgroAltitudeModeOnSurface*.

### DataType

Long

### Remarks

The altitude mode values are:

- *gmgroAltitudeModeOnSurface* = 0 -- Draped on the surface
- *gmgroAltitudeModeRelativeToSurface* = 1 -- Drawn relative to the
  surface
- *gmgroAltitudeModeRelativeToEllipsoid* = 2 -- Drawn relative to the
  ellipsoid

For 2D styles, this property is not supported and will be ignored.
