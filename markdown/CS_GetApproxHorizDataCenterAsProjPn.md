# GetApproxHorizDataCenterAsProjPntVal Method

### Description

The **GetApproxHorizDataCenterAsProjPntVal** method returns the
approximate horizontal data center as a projection point. This point is
returned as double values for the projection point\'s X and Y
coordinates.

### Syntax

object.**GetApproxHorizDataCenterAsProjPntVal(*lpProjectionX,
lpProjectionY*)**

### Elements

**object**

Required. The **CoordSystem** object.

**lpProjectionX**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Projection X coordinate of approximate horizontal
data center (in meters).

**lpProjectionY**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Projection Y coordinate of approximate horizontal
data center (in meters).

### Remarks

For more information on formatting and parsing projection point X and Y
values, see the [**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm)
object.
