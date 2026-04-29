# EccentricityStr Property

### Description

The **EccentricityStr** property sets or returns the eccentricity of the
reference ellipsoid using a formatted string. The eccentricity of the
reference ellipsoid is a unitless parameter.

This property can only be set if the ellipsoid is set to user-defined.
The ellipsoid can be set to user-defined by setting the
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property to
*cseUserDefined* or by setting the
[**EllipsoidStr**](CS_EllipsoidStr_Property.htm) property to
*user-defined (non-standard)*.

When setting the ellipsoid\'s eccentricity, the string assigned to the
**EccentricityStr** property must be a positive numeric string that is
equal or greater than 0.0 and less than 1.0.

------------------------------------------------------------------------

**Note:** Setting this property to less than 0.0, to 1.0 or greater, or
including one or more non-numeric characters will produce an error.

------------------------------------------------------------------------

### Syntax

object.**EccentricityStr**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write String

### Remarks

When this property is returned, the string is formatted using the
maximum amount of precision possible for the current eccentricity value.

Setting the reference ellipsoid to any value other than user-defined
automatically sets the eccentricity ellipsoid parameter.

Modifying the **EccentricityStr** property automatically recalculates
other ellipsoid parameters (flattening, flattening inverse, and polar
radius).

Modifying this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
