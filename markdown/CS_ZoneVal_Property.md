# ZoneVal Property

### Description

The **ZoneVal** property sets or returns the zone projection parameter
using a unitless Long value.

The **ZoneVal** property can only be set or referenced if the zone
parameter is a valid parameter of the currently assigned projection
algorithm. Referencing or attempting to set this property for
non-applicable projection algorithms results in an error. The zone
parameter is applicable when the projection algorithm is defined as ARC,
Gauss-Boaga, Gauss Conformal, Gauss-Kruger (3 or 6 degree), HR_HDKS,
KKJ, RT 90, State Plane Coordinate System 1927 or 1983, SWEREF 99,
Universal Transverse Mercator, or Japan Plane Rectangular.

### Syntax

object.**ZoneVal**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write Long

### Remarks

Changing the **ZoneVal** property value automatically changes the
**ZoneStr** property value. Depending on the currently assigned
projection algorithm, changing the **ZoneVal** property value may change
additional property values.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **ZoneVal** property to a predefined default
value (providing that the **ZoneVal** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **ZoneVal** property value resets the
**ZoneVal** property to its predefined value.

The valid range of zone numbers for for Gauss-Boaga is 1 -- 2. The valid
range for Gauss Conformal is 1 -- 9. Gauss-Kruger (3-degree) is 0
through 64. The valid range for Gauss-Kruger (6-degree) is 0-60. The
valid range for Japan Plane Rectangular is 1 through 19. The valid range
for Universal Transverse Mercator (either variant) is 1 through 60. The
valid range for KKJ is 0 -- 5. The valid values for the State Plane
Coordinate Systems are well-known and published by the U.S. National
Geodetic Survey.

For SWEREF 99, the value 0 indicates the special zone for the entire
nation and the zone number for all other zones is calculated from the
deg:min value for each zone's central meridian, as ((dd \* 100) + mm).
For HR_HDKS the desired display value is multiplied by 10 to produce the
zone number. For RT 90 the number of gon (grad) west (using negative
sign) or east of Stockholm for the zone's central meridian is multiplied
by 10 to produce the zone number. The valid range for ARC is 1 -- 18
(zones 10-18 are referenced using the letters A -- H plus J in some
standards). Setting the projection algorithm to Gauss-Kruger (3-degree)
or SWEREF 99 sets ZoneVal to 0. Setting the projection algorithm to
Universal Transverse Mercator sets ZoneVal to 15. Setting the projection
algorithm to UTM with Easting Zone Prefix sets ZoneVal to 32. Setting
the projection algorithm to either State Plane system sets ZoneVal to
101. Setting the projection algorithm to ARC, Gauss-Boaga, Gauss
Conformal, Gauss-Kruger (6-degree), or Japan Plane Rectangular sets
ZoneVal to 1. Setting the projection algorithm to KKJ sets ZoneVal to 3.
Setting the projection algorithm to HR_HDKS sets ZoneVal to 165. Setting
the projection algorithm to RT 90 sets ZoneVal to -25.

The valid zone numbers for SWEREF 99 are: 0, 1200, 1330, 1415, 1500,
1545, 1630, 1715, 1800, 1845, 2015, 2145, 2315. The valid zone numbers
for HR_HDKS are: 165, 50, 60. The valid zone numbers for RT 90 are: -75,
-50, -25, 0, 25, 50.
