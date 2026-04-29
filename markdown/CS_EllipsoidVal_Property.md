# EllipsoidVal Property

### Description

The **EllipsoidVal** property sets the reference ellipsoid used by the
**RefSpaceMgr** object by assigning a predefined ellipsoid constant to
the property. This property also returns the constant value for the
currently assigned ellipsoid.

------------------------------------------------------------------------

**Note:** The reference ellipsoid is used by many projection algorithms
for transforming points between the geographic and projected reference
spaces.

------------------------------------------------------------------------

The **EllipsoidVal** property can only be set if the geodetic datum is
set to user defined. If the geodetic datum is set to any other value,
the ellipsoid is preset, and cannot be changed without first changing
the geodetic datum. The geodetic datum can be set to user-defined by
setting the [**GeodeticDatumVal**](CS_GeodeticDatumVal_Property.htm)
property to *csgdUserDefined* or the
[**GeodeticDatumStr**](CS_GeodeticDatumStr_Property.htm) property to
*user-defined (non-standard)*.

Select the **Constant** button for a list of acceptable constants.

### Syntax

object.**EllipsoidVal**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write Constant

### Remarks

Setting the ellipsoid automatically sets the equatorial radius, polar
radius, eccentricity, flattening, and flattening inverse ellipsoid
parameters.
