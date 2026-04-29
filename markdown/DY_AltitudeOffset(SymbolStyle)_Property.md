# AltitudeOffset (SymbolStyle) Property

### Description

The **AltitudeOffset (SymbolStyle)** property specifies an altitude
value to be applied as an offset to the feature geometry Z values when
drawing features in a 3D map window. The Behavior Type is Constant or
Dynamic, the Node Location is Leaf node, the Animation is None, and the
default value is 0.0.

### DataType

Double

### Remarks

The **AltitudeOffset** property is stored in meters.

This value may be used when the **AltitudeUsesZ** value is either True
or False and the value of **AltitudeMode** is either
*gmgroAltitudeModeRelativeToSurface* or
*gmgroAltitudeModeRelativeToEllipsoid*. When the **AltitudeUsesZ** value
is False, the offset represents the altitude value to be applied to
features relative to either the surface or ellipsoid. For 2D styles,
this property is not supported and will be ignored.
