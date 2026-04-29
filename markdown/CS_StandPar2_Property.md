# StandPar2 Property

### Description

The **StandPar2** property uses a Double value (in radians, where
positive values increase towards north) to set or return the second
standard parallel projection parameter value.

The **StandPar2** property can only be set or referenced if the second
standard parallel parameter is a valid parameter of the currently
assigned projection algorithm. Referencing or attempting to set this
property for non-applicable projection algorithms results in an error.
The second standard parallel parameter is applicable when the projection
algorithm is defined as Albers Equal Area, Equidistant Conic, or Lambert
Conformal Conic (2SP). For these cases the **StandPar2** property is
read-write. The parameter is also applicable as read-only when the
projection algorithm is defined as Bipolar Oblique Conic Conformal or
when the projection algorithm is defined as either of the State Plane
Coordinate Systems and the zone is one of those that uses the Lambert
Conformal Conic (2SP) projection.

For the Bipolar Oblique Conic Conformal projection the **StandPar2**
property is the second official standard transformed parallel.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

Valid values accepted by the **StandPar2** property are always in
radians and must fall within the range of
![](CS_00000021.gif){border="0" width="37"
height="16"}to![](CS_00000022.gif){border="0" width="29"
height="16"}radians. Values outside of this range produce an error. In
this case, the property retains its last valid value. Some projection
algorithms may restrict the range of acceptable values more than others.

### Syntax

object.**StandPar2**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-only Double

### Remarks

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **StandPar2** property to a predefined default
value (providing that the **StandPar2** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **StandPar2** property value resets the
**StandPar2** property to its predefined value.
