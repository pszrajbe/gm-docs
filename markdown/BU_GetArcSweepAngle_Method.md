# GetArcSweepAngle Method

### Description

The **GetArcSweepAngle** method computes the sweep angle of an arc

### Syntax

object.**GetArcSweepAngle(*StartPoint, EndPoint, OriginPoint, Normal,
sweepAngle*)**

### Elements

**object**

Required. The **GeometryMath** object.

**StartPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***: The beginning point of the arc.

**EndPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** The ending point of the arc.

**OriginPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description:*** The origin of the arc.

**Normal**

***I/O***: Input ***R/O***: Required ***DataType***: Vector\
***Description:*** The vector perpendicular to the plane of the arc.

**sweepAngle**

***I/O***: Output ***R/O***: Required ***DataType***: Double\
***Description:*** The sweep angle of the arc.

### Remarks

The unit of the **sweepAngle** output parameter is radians.

**Note**: **GetArcSweepAngle** accepts the coordinates in whatever
coordinate system the data is in. When the coordinate system is set to
Geographic, **GetArcSweepAngle** is essentially working on a flat
(distorted) simple cylindrical projection plane, not on the spherical
surface of the earth.
