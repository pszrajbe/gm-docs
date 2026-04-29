# PointIsWithinArc Method

### Description

The **PointIsWithinArc** method returns True if *arcpoint* is within the
arc defined by *start*, *end* and *normal*; otherwise, it returns False.
The *arcpoint* is within the arc if the angle to arcpoint is between the
start and end angles.

### Syntax

object.**PointIsWithinArc(*start, end, normal, arcpoint*)**

### Elements

**object**

Required. The **GeoMathService** object.

**start**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**end**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**normal**

***I/O***: Input ***R/O***: Required ***DataType***: Vector \*\
***Description***:

**arcpoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks

Category: PGeoMath.BasicMath

Uses positional tolerance: Yes
