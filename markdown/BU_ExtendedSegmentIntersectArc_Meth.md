# ExtendedSegmentIntersectArc Method

### Description

The **ExtendedSegmentIntersectArc** method will compute the intersection
of an infinite segment with an arc. The segment, defined by ES1V1 and
ES1V2, is an infinite segment.

### Syntax

object.**ExtendedSegmentIntersectArc(*ES1V1, ES1V2, Arc,
IntersectionPoint1, IntersectionType1, IntersectionPoint2,
IntersectionType2*)**

### Elements

**object**

Required. The **GeometryMath** object.

**ES1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: First point defining the infinite segment.

**ES1V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** Second point defining the infinite segment.

**Arc**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:*** Arc for determining intersection.

**IntersectionPoint1**

***I/O***: Output ***R/O***: Required ***DataType***: Point\
***Description:*** First intersection between the infinite segment and
the arc.

**IntersectionType1**

***I/O***: Output ***R/O***: Required ***DataType***: Long\
***Description:*** Type of the first intersection.

**IntersectionPoint2**

***I/O***: Output ***R/O***: Required ***DataType***: Point\
***Description:*** Second intersection between the infinite segment and
the arc.

**IntersectionType2**

***I/O***: Output ***R/O***: Required ***DataType***: Long\
***Description:*** Type of the second intersection.

### Remarks

It is possible for zero, one or two intersections to exist. If an
intersection exists but does not occur between ES1V1 and ES1V2, then the
*IntersectionType* is EXTENDED_INTERSECTION. It is not necessary to
allocate space for the intersection point returned.

The possible values for *IntersectionType* are:

0: NO_INTERSECTION

1: ONE_INTERSECTION

2: TWO_INTERSECTION

3: EXTENDED_INTERSECTION
