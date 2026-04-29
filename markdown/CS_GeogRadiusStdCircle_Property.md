# GeogRadiusStdCircle Property

### Description

The **GeogRadiusStdCircle** property uses a Double value to set or
return the geographic radius of standard circle projection parameter.
This property is always in radians. This parameter is the radius of the
circle where the projection surface is tangent to or secant to the
ellipsoid, expressed as an angular (geographic) distance. Scale is true
along this standard circle.

The **GeogRadiusStdCircle** property can be set or referenced only if
the geographic radius of standard circle parameter is a valid parameter
of the currently assigned projection algorithm. Referencing or
attempting to set the property for non-applicable projection algorithms
results in an error. The geographic radius of standard circle parameter
is applicable when the projection algorithm is defined as North or South
Polar Stereographic, Stereographic, or Universal Polar Stereographic.

------------------------------------------------------------------------

**Note:** Some projection algorithms may not accept a change in the
property value. In this case, the property ignores the newly assigned
value and retains the preset value.

------------------------------------------------------------------------

Values accepted by the **GeogRadiusStdCircle** property fall within a
preset range. Values outside of this range produce an error. In this
case, the property retains its last valid value. The preset range for
all projections that use this parameter is the range of 0
to![](CS_00000025.gif){border="0" width="29" height="16"}radians.

### Syntax

object.**GeogRadiusStdCircle**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Double

### Remarks

Changing the **GeogRadiusStdCircle** property value will produce a
change in the scale reduction factor and vice versa.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **GeogRadiusStdCircle** property to a predefined
default value (providing that the **GeogRadiusStdCircle** property is
valid for the algorithm). Therefore, resetting either of these
projection algorithm properties after changing the
**GeogRadiusStdCircle** property value resets the
**GeogRadiusStdCircle** property to its predefined value.

The Universal Polar Stereographic projection presets the
**GeogRadiusStdCircle** property. For this projection the property is
read-only.

For the North or South Polar Stereographic and Universal Polar
Stereographic projections, and for the Stereographic projection when its
origin is at either pole, the standard circle is a parallel of latitude
and thus both the geographic radius of standard circle and latitude of
true scale parameters apply to the projection. In those cases they are
just two different ways of defining the circle. When the Stereographic
projection is defined with a non-polar origin then only the geographic
radius of standard circle parameter can be used.
