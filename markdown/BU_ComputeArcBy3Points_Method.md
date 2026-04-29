# ComputeArcBy3Points Method

### Description

The **ComputeArcBy3Points** method derives the remaining definition of a
circular arc from the start point, end point, and some other point on
the arc. The derived information consists of the normal that defines the
plane of the arc, the radius of the arc, and a flag specifying whether
the sweep angle of the arc is greater than 180 degrees ( radians).

### Syntax

module.**ComputeArcBy3Points(*start, arcPoint, end, normal, radius,
greaterThanPi*)**

### Elements

**module**

The **BasicMath** module.

**start**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The start point of the arc.

**arcPoint**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: Any point on the arc which is distinct from the start
and end point.

**end**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The end point of the arc.

**normal**

***I/O***: Output ***R/O:*** Required ***DataType:*** Vector object\
***Description***: The normal unit vector which defines the plane of the
arc.

**radius**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description***: The radius of the arc.

**greaterThanPi**

***I/O***: Output ***R/O:*** Required ***DataType:*** Boolean\
***Description***: A flag which specifies whether the sweep angle of the
arc is greater than radians (**True**) or less than or equal to radians
(**False**).

### Remarks

The ***normal*** unit vector which defines the plane of the arc also
defines the sweep direction of the arc using the right hand rule. The
arc will sweep in the direction of the curl of the fingers when the
thumb points in the direction of the ***normal***.

If the ***start*** point is the same as the ***arcPoint*** or ***end***
point, the ***normal*** will be set to the z-axis, the ***radius*** will
be 0.0, and the ***greaterThanPiFlag*** will be **False**. If the
***start*** point***, arcPoint***, and ***end*** points are colinear,
the ***normal*** will be set to the z-axis, the ***radius*** will be max
double, and the ***greaterThanPiFlag*** will be **True**.

**Note**: **ComputeArcBy3Points** accepts the coordinates in whatever
coordinate system the data is in. When the coordinate system is set to
Geographic, **ComputeArcBy3Points** is essentially working on a flat
(distorted) simple cylindrical projection plane, not on the spherical
surface of the earth.
