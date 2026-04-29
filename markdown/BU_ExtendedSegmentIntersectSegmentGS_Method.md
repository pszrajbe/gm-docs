# ExtendedSegmentIntersectSegment Method

### Description

The **ExtendedSegmentIntersectSegment** method returns the intersection
of a line with a segment. The line is defined by ES1V1 (extended segment
vertex 1) and ES1V2 (extended segment vertex 2). The segment is defined
by S2V1 (segment vertex 1) and S2V2 (segment vertex 2). IntersectionType
has the following return values: *gmgmsNoIntersection,
gmgmsOneIntersection, gmgmsExtendedIntersection, gmgmsGeometryOverlap*.
Select the Constants button for more information.

### Syntax

object.**ExtendedSegmentIntersectSegment(*ES1V1, ES1V2, S2V1, S2V2,
IntersectionPoint, IntersectionType*)**

### Elements

**object**

Required. The **GeoMathService** object.

**ES1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**ES1V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**S2V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**S2V2**

***I/O***: Inpput ***R/O***: Required ***DataType***: Point \*\
***Description***:

**IntersectionPoint**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\*\
***Description***:

**IntersectionType**

***I/O***: Output ***R/O***: Required ***DataType***:
IntersectionTypeEnum \*\
***Description***:

### Return Value

***DataType***: None\
***Description***:

### Remarks

Category: PGeoMath.GeometryMath

Uses positional tolerance: Yes
