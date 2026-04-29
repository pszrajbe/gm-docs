# AltitudeUsesZ (PictureStyle) Property

### Description

The **AltitudeUsesZ (PictureStyle)** property sets or gets whether the
existing geometry Z value(s) should be used as the altitude value for a
given feature style definition. The Behavior Type is Constant or
Dynamic, the Node Location is Leaf node, the Animation is None, and the
default value is True.

### DataType

Boolean

### Remarks

The AltitudeOffset property is stored in meters.

This property is only used if the value of **AltitudeMode** is either
*gmgroAltitudeModeRelativeToSurface* or
*gmgroAltitudeModeRelativeToEllipsoid*. For 2D styles, this property is
not supported and will be ignored.
