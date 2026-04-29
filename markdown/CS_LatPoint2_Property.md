# LatPoint2 Property

### Description

The **LatPoint2** property uses a Double value to set or return the
latitude of point 2 projection parameter value. This property is always
in radians with positive values increasing towards north.

The **LatPoint2** property can only be set or referenced if the latitude
of point 2 parameter is a valid parameter of the currently assigned
projection algorithm. Referencing or attempting to set the property for
non-applicable projection algorithms results in an error. The latitude
of point 2 parameter is applicable when the projection algorithm is
defined as Local Space Rectangular (LSR) or Oblique Mercator and the
azimuth definition mode is *csadmByTwoPoints*. For these cases the
**LatPoint2** property is read-write. The property is also applicable as
read-only when the projection algorithm is defined as Bipolar Oblique
Conic Conformal.

For the Local Space Rectangular projection this parameter is the
latitude of the second of two points used to define the orientation of
the X-axis. For the Oblique Mercator projection this parameter is the
latitude of the second of two points used to define the oblique central
line. For the Bipolar Oblique Conic Conformal projection this parameter
is the latitude of pole B, the northeast pole.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

### Syntax

object.**LatPoint2**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-Write Double

### Remarks

Depending on the currently assigned projection algorithm, changing the
**LatPoint2** property value may change additional property values, such
as the **AzimuthAng** property.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **LatPoint2** property to a predefined default
value (providing that the **LatPoint2** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **LatPoint2** property value resets the
**LatPoint2** property to its predefined value.

The Bipolar Oblique Conic Conformal projection presets the **LatPoint2**
property. For this projection the property is read-only.

For the Local Space Rectangular projection algorithm changing the
azimuth definition mode from *csadmDirect* to *csadmByTwoPoints* causes
the **LatPoint2** property to be set to the latitude of a point on the
LSR tangent plane one hundred kilometers away from the origin along the
X-axis. For the Oblique Mercator projection algorithm changing the
azimuth definition mode from *csadmDirect* to *csadmByTwoPoints* causes
the **LatPoint2** property to be set to the latitude of a point one
hundred kilometers away from the map center point along the oblique
central line in the direction indicated by the defining azimuth.
