# ComputeArcByOriginAndAngles Method

### Description

The **ComputeArcByOriginAndAngles** method returns *start* and *end* for
the arc defined by *origin*, *normal*, *radius*, *startAngle*, and
*sweepAngle*.

### Syntax

object.**ComputeArcByOriginAndAngles(*origin, normal, radius,
startAngle, sweepAngle, start, end*)**

### Elements

**object**

Required. The **GeoMathService** object.

**origin**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**normal**

***I/O***: Input ***R/O***: Required ***DataType***: Vector \*\
***Description***:

**radius**

***I/O***: Input ***R/O***: Required ***DataType***: DOUBLE\
***Description***:

**startAngle**

***I/O***: Input ***R/O***: Required ***DataType***: DOUBLE\
***Description***:

**sweepAngle**

***I/O***: Input ***R/O***: Required ***DataType***: DOUBLE\
***Description***:

**start**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\
***Description***:

**end**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\
***Description***:

### Return Value

***DataType***: None\
***Description***:

### Remarks

Category: PGeoMath.BasicMath

Uses positional tolerance: Yes
