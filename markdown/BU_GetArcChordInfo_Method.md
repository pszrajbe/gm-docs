# GetArcChordInfo Method

### Description

The **GetArcChordInfo** method computes information about the chord of
an arc. To compute this information, the **GetArcChordInfo** method is
given the start and end points of the arc, the normal that defines the
plane of the arc, and whether the sweep angle of the arc is greater that
180 degrees (pi radians). The chord information consists of half of the
chord length, the mid point on the chord, and the perpendicular bisector
of the chord. This information is needed by **GetArcOrigin** and
**GetArcMidPoint** to compute the arc origin and arc midpoint,
respectively.

### Syntax

module.**GetArcChordInfo(*start, end, normal, greaterThanPi, halfChord,
chordMiddle, bisector*)**

### Elements

**module**

The **BasicMath** module.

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

**greaterThanPi**

***I/O***: Input ***R/O:*** Required ***DataType:*** Boolean\
***Description***: A flag which specifies whether the sweep angle of the
arc is greater than radians (**True**) or less than or equal to radians
(**False**).

**halfChord**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description***: Half of the chord length.

**chordMiddle**

***I/O***: Output ***R/O:*** Required ***DataType:*** Point object\
***Description***: The mid point on the chord.

**bisector**

***I/O***: Output ***R/O:*** Required ***DataType:*** Vector object\
***Description***: The perpendicular bisector of the chord.

### Remarks

The **normal** unit vector which defines the plane of the arc also
defines the sweep direction of the arc using the right hand rule. The
arc will sweep in the direction of the curl of the fingers when the
thumb points in the direction of the **normal**.

The ***bisector*** vector will always point towards the origin of the
arc. If the start and end points are the same, the ***halfChord*** will
be 0.0, the ***chordMiddle*** will be the ***start*** point, and the
***bisector*** will be the y-axis.

**Note**: **GetArcChordInfo** accepts the coordinates in whatever
coordinate system the data is in. When the coordinate system is set to
Geographic, **GetArcChordInfo** is essentially working on a flat
(distorted) simple cylindrical projection plane, not on the spherical
surface of the earth.
