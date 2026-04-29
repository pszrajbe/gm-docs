# Orientation (PictureStyle) Property

### Description

The **Orientation (PictureStyle)** property specifies how a point
feature will be displayed in a 3D window relative to its origin. The
Behavior Type is Constant or Dynamic, the Node Location is Leaf node,
the Animation is None, and the default value is *gmgroOrientationFlat*.

### DataType

Long

### Remarks

The orientation values are:

- *gmgroOrientationFlat* = 0 -- Display flat over the surface/ellipsoid
- *gmgroOrientationUpright* = 1 -- Display facing upright

For 2D styles, this property is not supported and will be ignored.
