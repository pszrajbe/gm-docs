# PolarRad Property

### Description

The **PolarRad** property sets the polar radius value using a Double
value or returns the current polar radius value as a Double value. The
value is expressed in meters.

This property can only be set if the ellipsoid is set to user-defined.
The ellipsoid can be set to user-defined by setting the
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property to
*cseUserDefined* or by setting the
[**EllipsoidStr**](CS_EllipsoidStr_Property.htm) property to
*user-defined (non-standard)*.

The **PolarRad** property accepts a value greater than 0.0 and less than
or equal to the value of the **EquatorialRad** property.

### Syntax

object.**PolarRad**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write Double

### Remarks

Modifying the **PolarRad** property automatically recalculates the
flattening, inverse flattening, and eccentricity ellipsoid parameters
while holding the equatorial radius to its existing value.
