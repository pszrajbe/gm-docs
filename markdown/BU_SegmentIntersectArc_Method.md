# SegmentIntersectArc Method

### Description

The **SegmentIntersectArc** method will compute the intersection of a
segment (defined by two points) and an arc geometry.

### Syntax

object.**SegmentIntersectArc(*S1V1, S1V2, Arc, IntersectionPoint1,
IntersectionPoint2, IntersectionType*)**

### Elements

**object**

Required. The **GeometryMath** object.

**ES1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: First point defining the segment.

**ES1V2**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** Second point defining the segment.

**Arc**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:*** Arc to intersect.

**IntersectionPoint1**

***I/O***:Output **R/O**: **** Required **DataType**:Point\
***Description:*** First Intersection between segment and arc.

**IntersectionPoint2**

***I/O***: Output **R/O**: **** Required **DataType**:Point\
***Description:*** Second intersection between segment and arc.

**IntersectionType**

***I/O***: Output **R/O**: **** Required **DataType**:Long\
***Description:*** Type of intersections.

### Remarks

It is possible for zero, one, or two intersections to exist. It is not
necessary to allocate space for the intersection points returned.

Possible values for *IntersectionType* are:

0: NO_INTERSECTION

1: ONE_INTERSECTION

2: TWO_INTERSECTION
