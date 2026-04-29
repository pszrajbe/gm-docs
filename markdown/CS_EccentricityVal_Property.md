# EccentricityVal Property

### Description

The **EccentricityVal** property sets or returns the eccentricity of the
reference ellipsoid using a double precision value. The eccentricity of
the reference ellipsoid is a unitless parameter.

This property can only be set if the ellipsoid is set to user-defined.
The ellipsoid can be set to user-defined by setting the
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property to
*cseUserDefined* or by setting the
[**EllipsoidStr**](CS_EllipsoidStr_Property.htm) property to
*user-defined (non-standard)*.

The **EccentricityVal** property accepts a value equal or greater than
0.0 and less than 1.0.

------------------------------------------------------------------------

**Note:** Setting this property to less than 0.0 or to 1.0 or greater
will produce an error.

------------------------------------------------------------------------

### Syntax

object.**EccentricityVal**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write Double

### Remarks

Setting the reference ellipsoid to any value other than user-defined
automatically sets the eccentricity ellipsoid parameter.

Modifying the **EccentricityVal** property automatically recalculates
other ellipsoid parameters (flattening, flattening inverse, and polar
radius).

Modifying this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
