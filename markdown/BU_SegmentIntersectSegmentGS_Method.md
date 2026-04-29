# SegmentIntersectSegment Method

### Description

The **SegmentIntersectSegment** method returns the intersection of a
segment with a segment. The first segment is defined by S1V1 and S1V2,
and the segment is defined by S2V1 and S2V2. If an intersection exists,
the point is returned in IntersectionPoint. The type of intersection is
returned in IntersectionType with values of *gmgmsNoIntersection,
gmgmsOneIntersection*, or *gmgmsGeometryOverlap*. Select the Constants
button for more information.

### Syntax

object.**SegmentIntersectSegment(*S1V1, S1V2, S2V1, S2V2,
IntersectionPoint, IntersectionType*)**

### Elements

**object**

Required. The **GeoMathService** object.

**S1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**S1V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**S2V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**S2V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**IntersectionPoint**

***I/O***: Output ***R/O***: Required ***DataType***: Point\*\*\
***Description***:

**IntersectionType**

***I/O***: Output ***R/O***: Required ***DataType***:
IntersectionTypeEnum \*\
***Description***:

### Return Value

***DataType***: none\
***Description***:

### Remarks

Category: PGeoMath.GeometryMath

Uses positional tolerance: Yes
