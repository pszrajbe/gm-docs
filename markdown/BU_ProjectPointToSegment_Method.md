# ProjectPointToSegment Method

### Description

The **ProjectPointToSegment** method projects a point on to a segment
defined by start and end points and returns this closest point.

### Syntax

object.**ProjectPointToSegment(*startPt, endPt, pt*)**

### Elements

**object**

Required. The **GeometryMath** object.

**startPt**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: The start point of the segment.

**endPt**

***I/O***: Input ***R/O***: ***DataType***: Point\
***Description***: The end point of the segment

**pt**

***I/O***: Input ***R/O***: ***DataType***: point\
***Description***: The point to be projected.

### Return Value

***DataType***: ***Point***

### Remarks

The return is the perpendicular projection of point *pt* onto the
segment. If the projection is not on the segment, then the point
returned is the nearest end point.
