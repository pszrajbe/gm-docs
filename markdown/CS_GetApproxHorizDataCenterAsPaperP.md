# GetApproxHorizDataCenterAsPaperPntVal Method

### Description

The **GetApproxHorizDataCenterAsPaperPntVal** method returns the
approximate horizontal data center as a paper point. This point is
returned as double values for the paper point\'s X and Y coordinates.

### Syntax

object.**GetApproxHorizDataCenterAsPaperPntVal(*lpPaperX, lpPaperY*)**

### Elements

**object**

Required. The **CoordSystem** object.

**lpPaperX**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Paper X coordinate of approximate horizontal data
center (in meters).

**lpPaperY**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Paper Y coordinate of approximate horizontal data
center (in meters).

### Remarks

For more information on formatting and parsing paper point X and Y
values, see the [**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm)
object.
