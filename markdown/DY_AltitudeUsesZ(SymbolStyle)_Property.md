# AltitudeUsesZ (SymbolStyle) Property

### Description

The **AltitudeUsesZ (SymbolStyle)** property sets or gets whether the
existing geometry Z value(s) should be used as the altitude value for a
given feature style definition. The Behavior Type is Constant or
Dynamic, the Node Location is Leaf node, the Animation is None, and the
default value is True.

### DataType

Boolean

### Remarks

For 2½ D point collection geometries, each point in the collection is
used to calculate an altitude value when creating 3D objects in the 3D
map window (using the **3DObject** property). The unit for geometry Z
values is specified in the vertical storage unit property of the
associated coordinate system.

This property is only used if the value of **AltitudeMode** is either
*gmgroAltitudeModeRelativeToSurface* or
*gmgroAltitudeModeRelativeToEllipsoid*. For 2D styles, this property is
not supported and will be ignored.
