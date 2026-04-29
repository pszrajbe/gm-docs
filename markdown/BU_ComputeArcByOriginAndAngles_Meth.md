# ComputeArcByOriginAndAngles Method

### Description

The **ComputeArcByOriginAndAngles** method derives the remaining
definition of a circular arc given the origin, normal unit vector,
radius, start angle, and sweep angle of the arc. The derived information
consists of the start and end points of the arc.

### Syntax

module.**ComputeArcByOriginAndAngles(*origin, normal, radius,
startAngle, sweepAngle, start, end*)**

### Elements

**module**

The **BasicMath** module.

**origin**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The origin of the arc.

**normal**

***I/O***: Input ***R/O:*** Required ***DataType:*** Vector object\
***Description***: The normal unit vector which defines the plane of the
arc.

**radius**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: The radius of the arc.

**startAngle**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: The angle in radians where the arc begins. The angle
is measured from where the x-axis would be in the plane of the arc if
the **normal** was pointing down the z-axis.

**sweepAngle**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: The angle in radians which defines the sweep of the
arc measured from the **startAngle**.

**start**

***I/O***: Output ***R/O:*** Required ***DataType:*** Point object\
***Description***: The start point of the arc.

**end**

***I/O***: Output ***R/O:*** Required ***DataType:*** Point object\
***Description***: The end point of the arc.

### Remarks

The **normal** unit vector which defines the plane of the arc also
defines the sweep direction of the arc using the right hand rule. The
arc will sweep in the direction of the curl of the fingers when the
thumb points in the direction of the **normal**.

**Note**: **ComputeArcByOriginAndAngles** accepts the coordinates in
whatever coordinate system the data is in. When the coordinate system is
set to Geographic, **ComputeArcByOriginAndAngles** is essentially
working on a flat (distorted) simple cylindrical projection plane, not
on the spherical surface of the earth.
