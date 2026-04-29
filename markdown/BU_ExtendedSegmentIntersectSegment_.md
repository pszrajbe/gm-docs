# ExtendedSegmentIntersectSegment Method

### Description

The **ExtendedSegmentIntersectSegment** method will compute the
intersection of an infinite segment with a segment. The first segment,
defined by ES1V1 and ES1V2, is the infinite segment.

### Syntax

object.**ExtendedSegmentIntersectSegment(*ES1V1, ES1V2, S2V1, S2V2,
IntersectionPoint, IntersectionType*)**

### Elements

**object**

Required. The **GeometryMath** object.

**ES1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: First point defining the infinite segment.

**ES1V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** Second point defining the infinite segment.

**S2V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** First point defining the non-infinite segment.

**S2V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** Second point defining the non-infinite segment.

**IntersectionPoint**

***I/O***: Output ***R/O***: Required ***DataType***: Point\
***Description:*** The point at which the two segments intersect.

**IntersectionType**

***I/O***: Output ***R/O***: Required ***DataType***: Long\
***Description:*** The type of intersection.

### Remarks

It is possible for zero or one intersection to exist. If an intersection
exists but does not occur between ES1V1 and ES1V2, then the
*IntersectionType* is EXTENDED_INTERSECTION. *IntersectionType* has a
value of GEOMETRY_OVERLAP if the segments overlap between ES1V1 and
ES1V2. It is not necessary to allocate space for the intersection point
returned.

The possible values for *IntersectionType* are:

0: NO_INTERSECTION

1: ONE_INTERSECTION

3: EXTENDED_INTERSECTION

4: GEOMETRY_OVERLAP
