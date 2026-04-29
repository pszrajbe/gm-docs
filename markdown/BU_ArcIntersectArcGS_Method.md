# ArcIntersectArc Method

### Description

The **ArcIntersectArc** method returns the intersection(s) of an arc
with an arc. IntersectionType can have the following return values:
*gmgmsNoIntersection*, *gmgmsOneIntersection*, *gmgmsTwoIntersections*,
or *gmgmsGeometryOverlap*. Select the Constants button for more
information. If IntersectionType is *gmgmsOneIntersection*, NULL is
returned in IntersectionPoint2.

### Syntax

object.**ArcIntersectArc(*Arc1, Arc2, IntersectionPoint1,
IntersectionPoint2, IntersectionType***

### Elements

**object**

Required. The **GeoMathService** object.

**Arc1**

***I/O***: Input ***R/O***: Required ***DataType***: ArcGeometry \*\
***Description***:

**Arc2**

***I/O***: Input ***R/O***: Required ***DataType***: ArcGeometry \*\
***Description***:

**IntersectionPoint1**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\*\
***Description***:

**IntersectionPoint2**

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
