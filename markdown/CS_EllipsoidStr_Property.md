# EllipsoidStr Property

### Description

The **EllipsoidStr** property sets the reference ellipsoid used by the
**RefSpaceMgr** object by specifying a character string from a standard
list of ellipsoid character string names. This property also returns the
character string for the currently assigned ellipsoid.

------------------------------------------------------------------------

**Note:** The reference ellipsoid is used by many projection algorithms
for transforming points between the geographic and projected reference
spaces.

------------------------------------------------------------------------

The **EllipsoidStr** property can only be set if the geodetic datum is
set to user defined. If the geodetic datum is set to any other value,
the ellipsoid is preset, and cannot be changed without first changing
the geodetic datum. The geodetic datum can be set to user defined by
setting the [**GeodeticDatumVal**](CS_GeodeticDatumVal_Property.htm)
property to *csgdUserDefined* or the
[**GeodeticDatumStr**](CS_GeodeticDatumStr_Property.htm) property to
*user-defined (non-standard)*.

If using the **EllipsoidStr** property to set the ellipsoid, the string
assigned to this property must be an alpha-numeric character string that
matches an internal designation. The **GeogSpace.EllipsoidStrings.Item**
method returns the character string for any item in the ellipsoid
strings collection.

### Syntax

object.**EllipsoidStr**

### Elements

**object**

Required. The **GeogSpace** object

### DataType

Read-write string

### Remarks

Setting the reference ellipsoid to any value other than user-defined
automatically sets the equatorial radius, polar radius, eccentricity,
flattening, and flattening inverse ellipsoid parameters.
