# AltitudeUsesZ Property

### Description

The **AltitudeUsesZ** property sets or gets whether the existing
geometry Z value(s) should be used as the altitude value for a given
feature style definition. The Behavior Type is Constant or Dynamic, the
Node Location is Leaf node, the Animation is None, and the default value
is True.

### DataType

Boolean

### Remarks

The **AltitudeOffset** property is stored in meters.

For 2½ D area geometries, an average of the Z values is used to
calculate the altitude value when creating 3D objects in the 3D map
window (that is, specified in the **3DObject** property) or when
calculating the altitude for the base of extruded features. For an area
collection, the average for each area in the collection is independently
calculated. The unit for geometry Z values is specified in the vertical
storage unit property of the associated coordinate system. This
condition only applies to boundary styles.

This property is only used if the value of **AltitudeMode** is either
*gmgroAltitudeModeRelativeToSurface* or
*gmgroAltitudeModeRelativeToEllipsoid*. For 2D styles, this property is
not supported and will be ignored.
