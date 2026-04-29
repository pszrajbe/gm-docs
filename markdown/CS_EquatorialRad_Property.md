# EquatorialRad Property

### Description

The **EquatorialRad** property sets or returns the equatorial radius of
the reference ellipsoid using a double precision value in meters.

This property can only be set if the ellipsoid is set to user-defined.
The ellipsoid can be set to user-defined by setting the
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property to
*cseUserDefined* or by setting the
[**EllipsoidStr**](CS_EllipsoidStr_Property.htm) property to
*user-defined (non-standard)*.

When setting the **EquatorialRad** property the value must be greater
than 0.0.

### Syntax

object.**EquatorialRad**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write Double

### Remarks

Setting the reference ellipsoid to any value other than user-defined
automatically sets the equatorial radius parameter.

Modifying the **EquatorialRad** property automatically recalculates the
polar radius parameter. The eccentricity, flattening, and flattening
inverse are held constant.

Modifying this property after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).
