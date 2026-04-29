# SetApproxHorizDataCenterAsGeocPntVal Method

### Description

The **SetApproxHorizDataCenterAsGeocPntVal** method defines the
approximate horizontal data center using a geocentric point. This method
requires values for the geocentric point\'s X, Y, and Z coordinates as
inputs.

### Syntax

object.**SetApproxHorizDataCenterAsGeocPntVal(*GeocentricX, GeocentricY,
GeocentricZ*)**

### Elements

**object**

Required. The **CoordSystem** object.

**GeocentricX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Geocentric X coordinate of approximate horizontal
data center (in meters).

**GeocentricY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Geocentric Y coordinate of approximate horizontal
data center (in meters).

**GeocentricZ**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Geocentric Z coordinate of approximate horizontal
data center (in meters).

### Remarks

One use of the **SetApproxHorizDataCenterAsGeocPntVal** method might be
in the case of geometries constrained to integer storage, where this
method could be used to perform a parallel (rigid) shift of the data,
such that the approximate horizontal data center falls at the center of
the integer storage range.

Changing the data center after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).

For more information on formatting and parsing geocentric X, Y, and Z
values, see the [**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm)
object.
