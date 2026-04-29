# GetArcMidPoint Method

### Description

The **GetArcMidPoint** method determines the mid point on a circular arc
given the radius and chord information (typically computed by the
**GetChordInfo** method).

### Syntax

module.**GetArcMidPoint(*radius, greaterThanPi, halfChord, chordMiddle,
bisector, vNormal*)**

### Elements

**module**

The **BasicMath** module.

**radius**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: The radius of the arc.

**greaterThanPi**

***I/O***: Input ***R/O:*** Required ***DataType:*** Boolean\
***Description***: A flag which specifies whether the sweep angle of the
arc is greater than radians (**True**) or less than or equal to radians
(**False**).

**halfChord**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: Half of the chord length.

**chordMiddle**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point\
***Description***: The mid point on the chord.

**bisector**

***I/O***: Input ***R/O:*** Required ***DataType:*** Vector\
***Description***: The perpendicular bisector of the chord directed
toward the origin of the arc.

**vNormal**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description***: If not provided, the Z-value of the point returned is
the average of the Z-values of the start and end points.

### Return Value

***DataType***: **Point** object

### Remarks

If the ***halfChord*** length is greater than the ***radius***, the arc
in not a valid circular arc. However, no error will be returned, the
***halfChord*** will be adjusted to be equal to the ***radius***, and
the mid point will be computed.

**Note**: **GetArcMidPoint** accepts the coordinates in whatever
coordinate system the data is in. When the coordinate system is set to
Geographic, **GetArcMidPoint** is essentially working on a flat
(distorted) simple cylindrical projection plane, not on the spherical
surface of the earth.
