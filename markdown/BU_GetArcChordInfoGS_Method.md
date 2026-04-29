# GetArcChordInfo Method

### Description

The **GetArcChordInfo** method returns chord information (*halfChord*,
*chordMiddle* and *bisector*) of the arc defined by *start*, *end*,
*normal*, and *greaterThanPi*.

### Syntax

object.**GetArcChordInfo(*start, end, normal, greaterThanPi, halfChord,
chordMiddle, bisector*)**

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

**greaterThanPi**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***:

**halfChord**

***I/O***: Output ***R/O***: Required ***DataType***: DOUBLE \*\
***Description***:

**chordMiddle**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\
***Description***:

**bisector**

***I/O***: Output ***R/O***: Required ***DataType***: Vector \*\
***Description***:

### Return Value

***DataType***: None\
***Description***:

### Remarks

Category: PGeoMath.BasicMath

Uses positional tolerance: Yes
