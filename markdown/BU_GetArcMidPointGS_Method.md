# GetArcMidPoint Method

### Description

The **GetArcMidPoint** method returns the midpoint of the arc defined by
*radius*, *halfChord*, *greaterThanPiFlag*, *chordMiddle* and
*bisector*..

### Syntax

object.**GetArcMidPoint(*radius, greaterThanPi, halfChord, chordMiddle,
bisector, normal, result*)**

### Elements

**object**

Required. The **GeoMathService** object.

**radius**

***I/O***: Input ***R/O***: Required ***DataType***: DOUBLE\
***Description***:

**greaterThanPi**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***:

**halfChord**

***I/O***: Input ***R/O***: Required ***DataType***: DOUBLE\
***Description***:

**chordMiddle**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**bisector**

***I/O***: Input ***R/O***: Required ***DataType***: Vector \*\
***Description***:

**normal**

***I/O***: Input ***R/O***: Required ***DataType***: Vector\
***Description***:

### Return Value

***DataType***: Point\
***Description***:

### Remarks

Category: PGeoMath.BasicMath

Uses positional tolerance: No
