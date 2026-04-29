# VectorIsNull Method

### Description

The **VectorIsNull** method returns True if the vector has a magnitude
of zero; otherwise, it returns False. The function uses the positional
tolerance. If the magnitude of the vector is less than or equal to the
squared distance of the positional tolerance, the vector is considered
to be NULL.

### Syntax

object.**VectorIsNull(*vector*)**

### Elements

**object**

Required. The **GeoMathService** object.

**vector**

***I/O***: Input ***R/O***: Required ***DataType***: Vector \*\
***Description***:

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks

Category: PGeoMath.General

Uses positional tolerance: Yes
