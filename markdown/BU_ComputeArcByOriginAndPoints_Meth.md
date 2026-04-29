# ComputeArcByOriginAndPoints Method

### Description

The **ComputeArcByOriginAndPoints** method derives the remaining
definition of a circular arc given the origin, start point, end point,
and normal unit vector of the arc. The derived information consists of
the radius and a flag specifying whether the sweep angle of the arc is
greater than 180 degrees ( radians) .

### Syntax

module.**ComputeArcByOriginAndPoints(*origin, start, end, normal,
radius, greaterThanPi*)**

### Elements

**module**

The **BasicMath** module.

**origin**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The origin of the arc.

**start**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The start point of the arc.

**end**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The end point of the arc.

**normal**

***I/O***: Input ***R/O:*** Required ***DataType:*** Vector object\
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
thumb points in the direction of the ***normal***. The ***radius*** is
derived by taking the average distance between the ***origin*** to
***start*** and ***origin*** to ***end*** point. Note that if the
difference between the average and one of the distances exceeds the
positional tolerance (0.1 mm in version 5.0), an error is thrown.

**Note**: **ComputeArcByOriginAndPoints** accepts the coordinates in
whatever coordinate system the data is in. When the coordinate system is
set to Geographic, **ComputeArcByOriginAndPoints** is essentially
working on a flat (distorted) simple cylindrical projection plane, not
on the spherical surface of the earth.
