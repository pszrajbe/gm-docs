# LonPoint1 Property

### Description

The **LonPoint1** property uses a Double value to set or return the
longitude of point 1 projection parameter value. This property is always
in radians with positive values increasing towards east.

The **LonPoint1** property can only be set or referenced if the
longitude of point 1 parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set the
property for non-applicable projection algorithms results in an error.
The longitude of point 1 parameter is applicable when the projection
algorithm is defined as Local Space Rectangular (LSR) or Oblique
Mercator and the azimuth definition mode is *csadmByTwoPoints*. For
these cases the **LonPoint1** property is read-write. The property is
also applicable as read-only when the projection algorithm is defined as
Bipolar Oblique Conic Conformal.

For the Local Space Rectangular projection this parameter is the
longitude of the first of two points used to define the orientation of
the X-axis. For the Oblique Mercator projection this parameter is the
longitude of the first of two points used to define the oblique central
line. For the Bipolar Oblique Conic Conformal projection this parameter
is the longitude of pole A, the southwest pole.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

Valid values accepted by the **LonPoint1** property are always in
radians and must fall within the range of
![](CS_00000027.gif){border="0" width="20"
height="16"}to![](CS_00000028.gif){border="0" width="28"
height="16"}radians. Values outside of this range produce an error. In
this case, the property retains its last valid value.

------------------------------------------------------------------------

**Note:** With one exception the **LonPoint1** property normalizes
values set between![](CS_00000029.gif){border="0" width="13"
height="13"}and![](CS_00000030.gif){border="0" width="20"
height="16"}and between![](CS_00000031.gif){border="0" width="21"
height="13"}and![](CS_00000032.gif){border="0" width="28" height="16"}to
fall within the![](CS_00000033.gif){border="0" width="21" height="13"}
to![](CS_00000034.gif){border="0" width="13" height="13"}radian interval
and stores the normalized value. The exception is that no such
normalization occurs for the Oblique Mercator projection when the two
points used to define the oblique central line span across the 180
degree (![](CS_00000029.gif){border="0" width="13" height="13"} or
![](CS_00000031.gif){border="0" width="21" height="13"}) meridian.

------------------------------------------------------------------------

### Syntax

object.**LonPoint1**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-Write Double

### Remarks

Depending on the currently assigned projection algorithm, changing the
**LonPoint1** property value may change additional property values, such
as the **AzimuthAng** property.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **LonPoint1** property to a predefined default
value (providing that the **LonPoint1** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **LonPoint1** property value resets the
**LonPoint1** property to its predefined value.

The Bipolar Oblique Conic Conformal projection presets the **LonPoint1**
property. For this projection the property is read-only.

For the Local Space Rectangular and Oblique Mercator projection
algorithms changing the azimuth definition mode from *csadmDirect* to
*csadmByTwoPoints* causes the **LonPoint1** property to be set to the
value of the longitude of origin parameter (this is the longitude of the
map center point for Oblique Mercator).
