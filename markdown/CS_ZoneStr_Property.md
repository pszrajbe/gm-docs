# ZoneStr Property

### Description

The **ZoneStr** property sets or returns the zone projection parameter
using a formatted string.

The **ZoneStr** property can only be set or referenced if the zone
parameter is a valid parameter of the currently assigned projection
algorithm. Referencing or attempting to set this property for
non-applicable projection algorithms results in an error. The zone
parameter is applicable when the projection algorithm is defined as as
ARC, Gauss-Boaga, Gauss Conformal, Gauss-Kruger (3 or 6 degree),
HR_HDKS, KKJ, RT 90, State Plane Coordinate System 1927 or 1983, SWEREF
99, Universal Transverse Mercator, or Japan Plane Rectangular.

Almost all projection algorithms for which the zone parameter is a valid
parameter accept non-decimal positive numeric strings. The exceptions
are the *State Plane 1927* and *State Plane 1983* projection algorithms.
These zone strings have non-numeric zone names (such as "Alabama East").

For the Gauss-Boaga, Gauss Conformal, Gauss-Kruger, HR_HDKS, KKJ,
Universal Transverse Mercator, and Japan Plane Rectangular projections
the string is numeric while for the two State Plane Coordinate Systems
it is a zone name from a standard list of State Plane zone name strings.
For the SWEREF 99 system the string "TM" indicates the zone used for the
entire nation of Sweden while all other zones use "\<dd\> \<mm\>" where
dd and mm indicate two-digit degrees and minutes indicating the central
meridian of the zone. For the RT 90 system the string is the number of
gon (grad) west or east of Stockholm for the zone's central meridian,
with west represented by "V" and east by "O". For the ARC System the
string begins with a zone character (1-9, A-H, J) followed by either an
indication of North or South Pole for zones 9 or J or by an indication
of the latitude range for the remaining (non-polar) zones.

Setting the projection algorithm to Gauss-Kruger (3-degree) sets ZoneStr
to "0". Setting the projection algorithm to (standard) Universal
Transverse Mercator sets ZoneStr to "15". Setting the projection
algorithm to UTM with Easting Zone Prefix sets ZoneStr to "32". Setting
the projection algorithm to either State Plane system sets ZoneStr to
"Alabama East". Setting the projection algorithm to Gauss-Boaga, Gauss
Conformal, Gauss-Kruger (6-degree), or Japan Plane Rectangular sets
ZoneStr to "1". Setting the projection algorithm to KKJ sets ZoneStr to
"3". Setting the projection algorithm to HR_HDKS sets ZoneStr to "16.6".
Setting the projection algorithm to RT 90 sets ZoneStr to "2.5 gon V".
Setting the projection algorithm to SWEREF 99 sets ZoneStr to "TM".
Setting the projection algorithm to ARC sets ZoneStr to "1 (0 deg to 32
deg N)".

### Syntax

object.**ZoneStr**

### Elements

**object**

Required. The **ProjSpace** object.

### DataType

Read-write String

### Remarks

Changing the **ZoneStr** property value automatically changes the
**ZoneVal** property value. Depending on the currently assigned
projection algorithm, changing the **ZoneStr** property value may change
additional property values.

The [**ProjAlgorithmVal**](CS_ProjAlgorithmVal_Property.htm) or
[**ProjAlgorithmStr**](CS_ProjAlgorithmStr_Property.htm) property
automatically sets the **ZoneStr** property to a predefined default
value (providing that the **ZoneStr** property is valid for the
algorithm). Therefore, resetting either of these projection algorithm
properties after changing the **ZoneStr** property value resets the
**ZoneStr** property to its predefined value.
