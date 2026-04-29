# ProjectPointOnLineAtAngle Method

### Description

The **ProjectPointOnLineAtAngle** method, given a line segment defined
by the StartPoint and EndPoint, will derive the lines which pass through
the anchor point at the specified angle increment from the original line
segment and then project the reference point onto the closest derived
line and return the projected point.

### Syntax

ProjectPointOnLineAtAngle**(*StartPoint, EndPoint, AnchorPoint,
ReferencePoint, AngleIncrement*)**

### Elements

**StartPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: Start point of the input line segment

**EndPoint**

***I/O***: ***R/O***: Required ***DataType:*** Point\
***Description:*** End point of the input line segment

**AnchorPoint**

***I/O***: ***R/O***: Required ***DataType:*** Point\
***Description:*** Point used to define the location of the orthogonal
line

**ReferencePoint**

***I/O***: ***R/O***: Required ***DataType:*** Point\
***Description:*** point to be projected onto the orthognal line

**AngleIncrement**

***I/O***: ***R/O***: Required ***DataType:*** Double\
***Description:*** Angle increment used to derive the lines to which the
reference point will be projected. For example, an angle increment of 90
would be used to calculate a point orthogonal to the input line segment.

### Return Value

***DataType***: Point\
***Description:*** The point projected onto the closest derived line.

### Remarks

Must set the *PositionalTolerance*. Angle Increment is in degrees.

![](ProjectPoint.gif){border="0" width="317" height="194"}
