# FlatteningStr Property

### Description

The **FlatteningStr** property sets or returns the flattening of the
reference ellipsoid using a formatted string. The flattening of the
reference ellipsoid is a unitless parameter.

This property can only be set if the ellipsoid is set to user-defined.
The ellipsoid can be set to user-defined by setting the
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property to
*cseUserDefined* or by setting the
[**EllipsoidStr**](CS_EllipsoidStr_Property.htm) property to
*user-defined (non-standard)*.

When setting the ellipsoid's flattening, the string assigned to the
**FlatteningStr** property must be a positive numeric string that is
equal to or greater than 0.0 and less than 1.0.

------------------------------------------------------------------------

**Note:** Setting this property to less than 0.0, to 1.0 or greater, or
including one or more non-numeric characters will produce an error.

------------------------------------------------------------------------

### Syntax

object.**FlatteningStr**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write String

### Remarks

When this property is returned, the string is formatted using the
maximum amount of precision possible for the current flattening value.

Setting the reference ellipsoid to any value other than user-defined
automatically sets the flattening ellipsoid parameter.

Setting the flattening automatically causes a recalculation of the polar
radius, flattening inverse, and eccentricity ellipsoid parameter values.
The equatorial radius is held constant.

Modifying this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
