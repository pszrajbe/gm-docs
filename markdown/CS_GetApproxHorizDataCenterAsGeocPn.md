# GetApproxHorizDataCenterAsGeocPntVal Method

### Description

The **GetApproxHorizDataCenterAsGeocPntVal** method returns the
approximate horizontal data center as a geocentric point. This point is
returned as double values for the X, Y, and Z geocentric coordinates.

### Syntax

object.**GetApproxHorizDataCenterAsGeocPntVal(*pGeocentricX,
pGeocentricY, pGeocentricZ*)**

### Elements

**object**

Required. The **CoordSystem** object.

**pGeocentricX**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Geocentric X coordinate of approximate horizontal
data center (in meters).

**pGeocentricY**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Geocentric Y coordinate of approximate horizontal
data center (in meters).

**pGeocentricZ**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Geocentric Z coordinate of approximate horizontal
data center (in meters).

### Remarks

For more information on formatting and parsing geocentric X, Y, and Z
values, see the [**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm)
object.
