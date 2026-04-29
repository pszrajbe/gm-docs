# LatOfOrig Property

### Description

The **LatOfOrig** property uses a Double value to set or return the
latitude of origin projection parameter value. This property is always
in radians with positive values increasing towards north.

The **LatOfOrig** property can only be set or referenced if the latitude
of origin parameter is a valid parameter of the currently assigned
projection algorithm. Referencing or attempting to set the property for
non-applicable projection algorithms results in an error.

For most projection algorithms this parameter is the latitude of the
geographic origin of the projection. For the Laborde, Oblique Mercator,
Rectified Skew Orthomorphic, preset Hungarian (EOV and Oblique
Cylindric), and preset Switzerland LV projections this parameter refers
to the latitude of the map center. For each of the two State Plane
Coordinate System projections in the single case of the Alaska 1 zone
this parameter refers to the latitude of the map center. For the Lambert
Conformal Conic (1SP) projection, this parameter is sometimes referred
to as the single standard parallel.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

Valid values accepted by the **LatOfOrig** property are always in
radians and must fall within the range of
![](CS_00000023.gif){border="0" width="37"
height="16"}to![](CS_00000024.gif){border="0" width="29"
height="16"}radians. Values outside of this range produce an error. In
this case, the property retains its last valid value. Some projection
algorithms may restrict the range of acceptable values more than others.

### Syntax

object.**LatOfOrig**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double

### Remarks

Depending on the currently assigned projection algorithm, changing the
**LatOfOrig** property value may change additional property values.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **LatOfOrig** property to a predefined default
value (providing that the **LatOfOrig** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **LatOfOrig** property value resets the
**LatOfOrig** property to its predefined value.

The Bipolar Oblique Conic Conformal, British National Grid, Budapest
Stereographic, EOV, Hungarian Oblique Cylindric, Krovak, MK_TM, New
Brunswick Stereographic, New Zealand Map Grid, New Zealand Transverse
Mercator, RD (Amersfoort), SI_TM, Spherical Mercator for Visualization,
and Switzerland LV projections and the zoned projections (ARC,
Gauss-Boaga, Gauss Conformal, Gauss-Kruger, HR_HDKS, Japan Plane
Rectangular, KKJ, RT 90, SPCS, SWEREF 99, UPS, UTM) all preset the
**LatOfOrig** property and do not allow it to be modified directly. For
all of these cases the property is read-only.
