# PointInPolygon Method

### Description

The **PointInPolygon** method determines whether a point is inside a
polygon.

### Syntax

object.**PointInPolygon(*pInputPoint, polygon*)**

### Elements

**object**

Required. The **GeometryMath** object.

**pInputPoint**

***I/O***: Input ***R/O***: Required ***DataType***: point\
***Description***: The input point, to be determined whether it is
inside or outside the polygon.

**pPolygon**

***I/O***: Input ***R/O***: Required ***DataType***: Points\
***Description***: The input point is tested to see if it is inside or
outside of this polygon.

### Return Value

***DataType***: Long

### Remarks

The method returns a -1 if the point is outside the polygon, 0 if on the
polygon, and a 1 if it is in the polygon.

This method requires the polygon to be described as a **Points**
collection. To create an ordered **Points** collection for a
**CompositePolygonGeometry** object, first pass it through the
**StrokeGeometry** method.
