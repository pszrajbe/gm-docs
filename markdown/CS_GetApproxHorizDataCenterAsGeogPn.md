# GetApproxHorizDataCenterAsGeogPntVal Method

### Description

The **GetApproxHorizDataCenterAsGeogPntVal** method returns the
approximate horizontal data center as a geographic point. This point is
returned as double values for the geographic point\'s longitude and
latitude.

### Syntax

object.**GetApproxHorizDataCenterAsGeogPntVal(*lpLongitude,
lpLatitude*)**

### Elements

**object**

Required. The **CoordSystem** object.

**lpLongitude**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Longitude of approximate horizontal data center (in
radians).

**lpLatitude**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Latitude of approximate horizontal data center (in
radians).

### Remarks

For more information on formatting and parsing geographic longitude and
latitude values, see the
[**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm) object.
