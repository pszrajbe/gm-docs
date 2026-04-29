# LatPoint1 Property

### Description

The **LatPoint1** property uses a Double value to set or return the
latitude of point 1 projection parameter value. This property is always
in radians with positive values increasing towards north.

The **LatPoint1** property can only be set or referenced if the latitude
of point 1 parameter is a valid parameter of the currently assigned
projection algorithm. Referencing or attempting to set the property for
non-applicable projection algorithms results in an error. The latitude
of point 1 parameter is applicable when the projection algorithm is
defined as Local Space Rectangular (LSR) or Oblique Mercator and the
azimuth definition mode is *csadmByTwoPoints*. For these cases the
**LatPoint1** property is read-write. The property is also applicable as
read-only when the projection algorithm is defined as Bipolar Oblique
Conic Conformal.

For the Local Space Rectangular projection this parameter is the
latitude of the first of two points used to define the orientation of
the X-axis. For the Oblique Mercator projection this parameter is the
latitude of the first of two points used to define the oblique central
line. For the Bipolar Oblique Conic Conformal projection this parameter
is the latitude of pole A, the southwest pole.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

### Syntax

object.**LatPoint1**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-Write Double

### Remarks

Depending on the currently assigned projection algorithm, changing the
**LatPoint1** property value may change additional property values, such
as the **AzimuthAng** property.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **LatPoint1** property to a predefined default
value (providing that the **LatPoint1** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **LatPoint1** property value resets the
**LatPoint1** property to its predefined value.

The Bipolar Oblique Conic Conformal projection presets the **LatPoint1**
property. For this projection the property is read-only.

For the Local Space Rectangular and Oblique Mercator projection
algorithms changing the azimuth definition mode from *csadmDirect* to
*csadmByTwoPoints* causes the **LatPoint1** property to be set to the
value of the latitude of origin parameter (this is the latitude of the
map center point for Oblique Mercator).
