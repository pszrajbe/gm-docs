# ProjectPointOnLineAtAngle Method

### Description

The **ProjectPointOnLineAtAngle** method, given a line segment defined
by the *StartPt* and *EndPt*, derives the lines which pass through the
anchor point at the specified angle increment from the original line
segment, and then projects the reference point onto the closest derived
line, and returns the projected point.

### Syntax

object.**ProjectPointOnLineAtAngle(*StartPt, EndPt, AnchorPt,
ReferencePt, angle*)**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**StartPt**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**EndPt**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**AnchorPt**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**ReferencePt**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**angle**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***:

### Return Value

***DataType***: Point\
***Description***:

### Remarks

Category: PAdvGMth.AdvGeometryMath

Uses positional tolerance: Yes
