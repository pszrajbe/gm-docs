# GeodeticDatumVal Property

### Description

The **GeodeticDatumVal** property specifies the horizontal geodetic
datum referenced by all of the reference spaces of the **RefSpaceMgr**
object. The horizontal geodetic datum is specified using a constant
value from an enumeration. Select the **Constant** button for a list of
acceptable constants.

------------------------------------------------------------------------

**Note:** The geodetic datum defines the reference ellipsoid. This
ellipsoid is used by many projection algorithms for transforming points
between the geographic and projected reference spaces.

------------------------------------------------------------------------

### Syntax

object.**GeodeticDatumVal**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write Constant

### Remarks

If the geodetic datum is set to user-defined, the ellipsoid can be set
using the [**EllipsoidStr**](CS_EllipsoidStr_Property.htm) or
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property. If the
geodetic datum is not user-defined, the ellipsoid is preset and cannot
be changed.

This property cannot be set to the value *csgdUndefined* as that would
leave the containing **RefSpaceMgr** object in an unstable condition.

This property cannot be used to specify a named datum from the
*NamedHDatum.ini* configuration file. The **GeodeticDatumStr** property
must be used to specify a named datum. When the **GeodeticDatumStr**
property is used to specify a named datum this property will return the
value *csgdNamed*, which by itself is an ambiguous definition of the
horizontal geodetic datum. When the value *csgdNamed* is obtained the
caller must then reference the **GeodeticDatumStr** property to obtain a
non-ambiguous definition of the geodetic datum.

Setting the projection algorithm (of the **ProjSpace** object contained
within the same **RefSpaceMgr** that contains the **GeogSpace** object
in question) to certain values causes the geodetic datum to be preset
and unchangeable. These preset systems include British National Grid,
Budapest Stereographic, both New Brunswick Stereographic systems, EOV,
the three Hungarian Oblique Cylindric systems, HR_HDKS, both Japan Plane
Rectangular systems, KKJ, MK_TM, New Zealand Map Grid, New Zealand
Transverse Mercator, RD (Amersfoort), RT 90, SI_TM, Spherical Mercator
for Visualization, SWEREF 99, both Swiss LV systems, and State Plane
Coordinate System 1927. Setting the projection algorithm to State Plane
Coordinate System 1983 presets the datum to \"North American 1983\" from
which it may be changed only to \"North American 1983 - HARN\". Setting
the projection algorithm to Gauss-Boaga presets the datum to
csgdRome1940 from which it may be changed only to csgdMonteMario. An
exception for these preset systems is that a named datum may be used
with them provided that its base standard datum is the appropriate
preset datum.
