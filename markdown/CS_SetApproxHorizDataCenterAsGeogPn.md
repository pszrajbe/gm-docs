# SetApproxHorizDataCenterAsGeogPntVal Method

### Description

The **SetApproxHorizDataCenterAsGeogPntVal** method defines the
approximate horizontal data center using a geographic point. This method
requires values for the geographic point\'s longitude and latitude as
inputs.

### Syntax

object.**SetApproxHorizDataCenterAsGeogPntVal(*Longitude, Latitude*)**

### Elements

**object**

Required. The **CoordSystem** object.

**Longitude**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Longitude of approximate horizontal data center (in
radians).

**Latitude**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Latitude of approximate horizontal data center (in
radians).

### Remarks

One use of the **SetApproxHorizDataCenterAsGeogPntVal** method method
might be in the case of geometries constrained to integer storage, where
this method could be used to perform a parallel (rigid) shift of the
data, such that the approximate horizontal data center falls at the
center of the integer storage range.

Changing the data center after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).

For more information on formatting and parsing geographic longitude and
latitude values, see the
[**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm) object.
