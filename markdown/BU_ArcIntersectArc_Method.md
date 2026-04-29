# ArcIntersectArc Method

### Description

The **ArcIntersectArc** method will compute the intersection of two arc
geometries.

### Syntax

object.**ArcIntersectArc(*Arc1, Arc2, IntersectionPoint1,
IntersectionPoint2, IntersectionType*)**

### Elements

**object**

Required. The **GeometryMath** object.

**Arc1**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: First arc.

**Arc2**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:*** Second arc

**IntersectionPoint1**

***I/O***: *Output* **R/O**: **** Required **DataType**: **** Point\
***Description:*** First intersection between the two arcs.

**IntersectionPoint2**

***I/O***: *Output* **R/O**: **** Required **DataType**: **** Point\
***Description:*** Second intersection between the two arcs.

**IntersectionType**

***I/O***: *Output* **R/O**: **** Required **DataType**: **** Long\
***Description:*** The type of intersections.

### Remarks

It is possible for zero, one, or two intersections to exist. It is also
possible that the two arcs to overlap either in whole or part. It is not
necessary to allocate space for the intersection points returned

Possible values for *IntersectionType* are:

0: NO_INTERSECTION

1: ONE_INTERSECTION

2: TWO_INTERSECTION

4: GEOMETRY_OVERLAP
