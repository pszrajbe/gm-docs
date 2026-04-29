# FlatteningInverseStr Property

### Description

The **FlatteningInverseStr** property sets or returns the flattening
inverse of the reference ellipsoid using a formatted string. The
flattening inverse of the reference ellipsoid is a unitless parameter.

This property can only be set if the ellipsoid is set to user-defined.
The ellipsoid can be set to user-defined by setting the
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property to
*cseUserDefined* or by setting the
[**EllipsoidStr**](CS_EllipsoidStr_Property.htm) property to
*user-defined (non-standard)*.

When setting the ellipsoid's flattening inverse, the string assigned to
the **FlatteningInverseStr** property must be a numeric string greater
than 1.0.

------------------------------------------------------------------------

**Note:** Setting this property to less than or equal to 1.0 or
including one or more non-numeric characters will produce an error.

------------------------------------------------------------------------

### Syntax

object.**FlatteningInverseStr**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write String

### Remarks

In the special case of an ellipsoid which is a sphere, eccentricity and
flattening are both zero and the flattening inverse parameter value
becomes infinite. In that case, this property will return the
(localized) string "infinite - sphere". Code which needs to set or
detect this case should use the eccentricity or flattening parameter and
the value zero.

When this property is returned, the string is formatted using the
maximum amount of precision possible for the current flattening inverse
value.

Setting the reference ellipsoid to any value other than user-defined
automatically sets the flattening inverse ellipsoid parameter.

Setting the flattening inverse automatically causes a recalculation of
the polar radius, flattening, and eccentricity ellipsoid parameter
values. The equatorial radius is held constant.

Modifying this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
