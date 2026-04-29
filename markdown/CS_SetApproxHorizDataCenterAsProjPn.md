# SetApproxHorizDataCenterAsProjPntVal Method

### Description

The **SetApproxHorizDataCenterAsProjPntVal** method sets the approximate
horizontal data center using a projection point. This method requires
values for the projection point\'s X and Y coordinates as inputs.

### Syntax

object.**SetApproxHorizDataCenterAsProjPntVal(*ProjectionX,
ProjectionY*)**

### Elements

**object**

Required. The **CoordSystem** object.

**ProjectionX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Projection X coordinate of approximate horizontal
data center (in meters).

**ProjectionY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Projection Y coordinate of approximate horizontal
data center (in meters).

### Remarks

One use of the **SetApproxHorizDataCenterAsProjPntVal** method might be
in the case of geometries constrained to integer storage, where this
method could be used to perform a parallel (rigid) shift of the data,
such that the approximate horizontal data center falls at the center of
the integer storage range.

Changing the data center after coordinate data has been collected for
persistent storage invalidates subsequent coordinate system operations
and many operations dependent on the coordinate system (such as
measurement).

For more information on formatting and parsing projection X and Y
values, see the [**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm)
object.
