# SegmentIntersectArc Method

### Description

The **SegmentIntersectArc** method returns the intersection(s) of a
segment with an arc. The segment is defined by S1V1 (segment vertex 1)
and S2V2 (segment vertex 2). IntersectionType can have the following
return values: *gmgmsNoIntersection, gmgmsOneIntersection*, or
*gmgmsTwoIntersections*. Select the Constants button for more
information. If IntersectionType is gmgmsOneIntersection, NULL is
returned in IntersectionPoint2.

### Syntax

object.**SegmentIntersectArc(*S1V1, S1V2, Arc, IntersectionPoint1,
IntersectionPoint2, IntersectionType*)**

### Elements

**object**

Required. The **GeoMathService** object.

**S1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**S1V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**Arc**

***I/O***: Input ***R/O***: Required ***DataType***: ArcGeometry \*\
***Description***:

**IntersectionPoint1**

***I/O***: Output ***R/O***: Required ***DataType***: Point\*\*\
***Description***:

**IntersectionPoint2**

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
