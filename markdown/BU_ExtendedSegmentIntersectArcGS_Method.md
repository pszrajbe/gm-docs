# ExtendedSegmentIntersectArc Method

### Description

The **ExtendedSegmentIntersectArc** method returns the intersection(s)
of a line with an arc. The line is defined by ES1V1 (extended segment
vertex 1) and ES1V2 (extended segment vertex 2). Each return type
(IntersectionType1 and IntersectionType2) can have the following return
values: *gmgmsNoIntersection, gmgmsOneIntersection,
gmgmsExtendedIntersection*, or *gmgmsGeometryOverlap*. Select the
Constants button for more information.

### Syntax

object.**ExtendedSegmentIntersectArc(*ES1V1, ES1V2, Arc,
IntersectionPoint1, IntersectionType1, IntersectionPoint2,
IntersectionType2*)**

### Elements

**object**

Required. The **GeoMathService** object.

**ES1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**ES1V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

**Arc**

***I/O***: Input ***R/O***: Required ***DataType***: ArcGeometry \*\
***Description***:

**IntersectionPoint1**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\*\
***Description***:

**IntersectionType1**

***I/O***: Output ***R/O***: Required ***DataType***:
IntersectionTypeEnum \*\
***Description***:

**IntersectionPoint2**

***I/O***: Output ***R/O***: Required ***DataType***: Point \*\*\
***Description***:

**IntersectionType2**

***I/O***: Output ***R/O***: Required ***DataType***:
IntersectionTypeEnum \*\
***Description***:

### Return Value

***DataType***: None\
***Description***:

### Remarks

Category: PGeoMath.GeometryMath

Uses positional tolerance: Yes
