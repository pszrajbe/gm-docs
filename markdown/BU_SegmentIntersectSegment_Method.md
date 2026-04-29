# SegmentIntersectSegment Method

### Description

The **SegmentIntersectSegment** method will compute the intersection of
two segments

### Syntax

object.**SegmentIntersectSegment(*S1V1, S1V2, S2V1, S2V2,
IntersectionPoint, IntersectionType*)**

### Elements

**object**

Required. The **GeometryMath** object.

**S1V1**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: First Point defining the first segment.

**S1V2**

***I/O***:Input **R/O**: **** Required **DataType**:Point
***Description:*** Second Point defining the first segment.

**S2V1**

***I/O***:Input **R/O**: **** Required **DataType**:Point\
***Description:*** First Point defining the second segment.

**S2V2**

***I/O***:Input **R/O**: **** Required **DataType**:Point\
***Description:*** Second Point defining the second segment.

**IntersectionPoint**

***I/O***: Output **R/O**: **** Required **DataType**:Point\
***Description:*** The point at which the two segments intersect.

**IntersectionType**

***I/O***: Output **R/O**: **** Required **DataType**:Long\
***Description:*** The type of intersection.

### Remarks

It is possible for zero or one intersection to exist. It is not
necessary to allocate space for the intersection point returned.

The possible values for *IntersectionType* are:

0: NO_INTERSECTION

1: ONE_INTERSECTION

4: GEOMETRY_OVERLAP
