# AltitudeUsesZ (TextStyle) Property

### Description

The **AltitudeUsesZ (TextStyle)** property sets or gets whether the
existing geometry Z value(s) should be used as the altitude value for a
given feature style definition. The Behavior Type is Constant or
Dynamic, the Node Location is Leaf node, the Animation is None, and the
default value is True.

### DataType

Boolean

### Remarks

This property is only used if the value of **AltitudeMode** is either
*gmgroAltitudeModeRelativeToSurface* or
*gmgroAltitudeModeRelativeToEllipsoid*. For 2D styles, this property is
not supported and will be ignored.
