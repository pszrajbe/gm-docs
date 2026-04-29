# GeodeticDatumStr Property

### Description

The **GeodeticDatumStr** property specifies the horizontal geodetic
datum referenced by all of the reference spaces of the **RefSpaceMgr**
object. The horizontal geodetic datum is specified using a string from a
list of standard (predefined) or named (configurable) geodetic datum
character string names.

------------------------------------------------------------------------

**Note:** The geodetic datum defines the reference ellipsoid. This
ellipsoid is used by many projection algorithms for transforming points
between the geographic and projected reference spaces.

------------------------------------------------------------------------

The list of standard (predefined) or named (configurable) geodetic datum
character string names may be obtained using the
**GeodeticDatumStrings** collection object returned from the
**GeogSpace.GeodeticDatumStrings** property.

### Syntax

object.**GeodeticDatumStr**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write String

### Remarks

If the geodetic datum is set to user-defined, the ellipsoid can be set
using the [**EllipsoidStr**](CS_EllipsoidStr_Property.htm) or
[**EllipsoidVal**](CS_EllipsoidVal_Property.htm) property. If the
geodetic datum is not user-defined, the ellipsoid is preset and cannot
be changed.

Named horizontal geodetic datums are defined in the *NamedHDatum.ini*
configuration file.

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
the projection to Gauss-Boaga (Italian zones) presets the datum to "Rome
1940" from which it may be changed only to "Monte Mario." An exception
for these preset systems is that a named datum may be used with them
provided that its base standard datum is the appropriate preset datum.
