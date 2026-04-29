# CreateFillet Method

### Description

The **CreateFillet** method lets you construct a circular fillet (arc)
between two unparallel line segments.

### Syntax

object.**CreateFillet(*Line1Point1, Line1Point2, Line2Point1,
Line2Point2, InputPoint, CenterPoint, TangentPoint1, TangentPoint2,
Created*)**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**Line1Point1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: First point of the first line.

**Line1Point2**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: Second point of the first line.

**Line2Point1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: First point of the second line.

**Line2Point2**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: Second point of the second line.

**InputPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: Point used to determine which of the four possible
fillets to generate.

**CenterPoint**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\*\
***Description***: Second or middle point of an arc that defines the new
fillet.

**TangentPoint1**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\*\
***Description***: First point of an arc that defines the new fillet.

**TangentPoint2**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\*\
***Description***: Third point of an arc that defines the new fillet.

**Created**

***I/O***: Output ***R/O***: Required ***DataType***: VARIANT_BOOL \*\
***Description***: Informs the calling routine whether or not the fillet
was created.

### Return Value

***DataType***: none\
***Description***:

### Remarks

Category: PAdvGMth.AdvGeometryMath

Uses positional tolerance: No

If the two lines defined by the input points are parallel or coincident,
**CreateFillet** does not create a fillet.
