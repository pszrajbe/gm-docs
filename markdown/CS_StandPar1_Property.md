# StandPar1 Property

### Description

The **StandPar1** property uses a Double value (in radians, where
positive values increase towards north) to set or return the first
standard parallel projection parameter value.

The **StandPar1** property can only be set or referenced if the first
standard parallel parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set this
property for non-applicable projection algorithms results in an error.
The first standard parallel parameter is applicable when the projection
algorithm is defined as Albers Equal Area, Cylindrical Equirectangular,
Equidistant Conic, or Lambert Conformal Conic (2SP). For these cases the
**StandPar1** property is read-write. The parameter is also applicable
as read-only when the projection algorithm is defined as Bipolar Oblique
Conic Conformal or when the projection algorithm is defined as either of
the State Plane Coordinate Systems and the zone is one of those that
uses the Lambert Conformal Conic (2SP) projection, or when the
projection algorithm is defined as the ARC System and the zone is not
one of the polar zones.

For the Bipolar Oblique Conic Conformal projection the **StandPar1**
property is the first official standard transformed parallel. For the
Cylindrical Equirectangular projection it is the single standard
parallel. For the non-polar zones of the ARC system this is the single
standard parallel for the zone, also called the zone's standard
latitude.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

Valid values accepted by the **StandPar1** property are always in
radians and must fall within the range of
![](CS_00000019.gif){border="0" width="37"
height="16"}to![](CS_00000020.gif){border="0" width="29"
height="16"}radians. Values outside of this range produce an error. In
this case, the property retains its last valid value. Some projection
algorithms may restrict the range of acceptable values more than others.

### Syntax

object.**StandPar1**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-only Double

### Remarks

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **StandPar1** property to a predefined default
value (providing that the **StandPar1** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **StandPar1** property value resets the
**StandPar1** property to its predefined value.
