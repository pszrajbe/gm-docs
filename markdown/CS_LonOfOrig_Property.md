# LonOfOrig Property

### Description

The **LonOfOrig** property uses a Double value to set or return the
longitude of origin projection parameter value. This property is always
in radians with positive values increasing towards east.

The **LonOfOrig** property can only be set or referenced if the
longitude of origin parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set the
property for non-applicable projection algorithms results in an error.

For most projection algorithms this parameter is the longitude of the
geographic origin of the projection. For the Laborde, Oblique Mercator,
Rectified Skew Orthomorphic, preset Hungarian (EOV and Oblique
Cylindric), and preset Switzerland LV projections this parameter refers
to the longitude of the map center. For each of the two State Plane
Coordinate System projections in the single case of the Alaska 1 zone
this parameter refers to the longitude of the map center.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

Valid values accepted by the **LonOfOrig** property are always in
radians and must fall within the range of
![](CS_00000027.gif){border="0" width="20"
height="16"}to![](CS_00000028.gif){border="0" width="28"
height="16"}radians. Values outside of this range produce an error. In
this case, the property retains its last valid value.

------------------------------------------------------------------------

**Note:** This **LonOfOrig** property normalizes values set
between![](CS_00000029.gif){border="0" width="13"
height="13"}and![](CS_00000030.gif){border="0" width="20"
height="16"}and between![](CS_00000031.gif){border="0" width="21"
height="13"}and![](CS_00000032.gif){border="0" width="28" height="16"}to
fall within the![](CS_00000033.gif){border="0" width="21" height="13"}
to![](CS_00000034.gif){border="0" width="13" height="13"}radian interval
and stores the normalized value.

------------------------------------------------------------------------

### Syntax

object.**LonOfOrig**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double

### Remarks

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **LonOfOrig** property to a predefined default
value (providing that the **LonOfOrig** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **LonOfOrig** property value resets the
**LonOfOrig** property to its predefined value.

The Bipolar Oblique Conic Conformal, British National Grid, Budapest
Stereographic, EOV, Hungarian Oblique Cylindric, Krovak, MK_TM, New
Brunswick Stereographic, New Zealand Map Grid, New Zealand Transverse
Mercator, RD (Amersfoort), SI_TM, Spherical Mercator for Visualization,
and Switzerland LV projections and the zoned projections (ARC,
Gauss-Boaga, Gauss Conformal, Gauss-Kruger, HR_HDKS, Japan Plane
Rectangular, KKJ, RT 90, SPCS, SWEREF 99, UPS, UTM) all preset the
**LonOfOrig** property and do not allow it to be modified directly. For
all of these cases the property is read-only.

For the Oblique Mercator projection algorithm the **LonOfOrig** property
is read-write when the azimuth definition mode is *csadmDirect* and
read-only when the [azimuth definition
mode](CS_AzimuthDefinitionMode_Property.htm) is *csadmByTwoPoints*.
