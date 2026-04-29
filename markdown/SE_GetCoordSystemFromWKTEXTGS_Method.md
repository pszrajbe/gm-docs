# GetCoordSystemFromWKTEXT Method

### Description

The **GetCoordSystemFromWKTEXT** method returns a coordinate system
object that corresponds to the given WKTEXT (Well-Known Text) string in
Oracle.

### Syntax

object.**GetCoordSystemFromWKTEXT(*strWKTEXT*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**strWKTEXT**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The given WKTEXT string.

### Return Value

***DataType***: **CoordSystem**\
***Description***: The coordinate system object that corresponds to the
given WKTEXT string.

### Remarks

This function does not involve a connection to Oracle by the Service.
The given WKTEXT is parsed, and a coordinate system object is created
that is sent back to the caller. The parsing of the WKTEXT is hardcoded
when it comes to reading the elements (datum, ellipsoid, projection, and
so on). It is able to create a coordinate system object from a WKTEXT as
long as the included coordinate system information is supported by
Intergraph\'s Coordinate System Services.

If the given WKTEXT string cannot be interpreted, an error is returned.
