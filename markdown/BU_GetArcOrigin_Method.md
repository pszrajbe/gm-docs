# GetArcOrigin Method

### Description

The **GetArcOrigin** method computes the origin of a circular arc given
the radius and chord information (typically computed from
**GetChordInfo)**.

### Syntax

module.**GetArcOrigin(*radius, halfChord, chordMiddle, bisector,
vNormal*)**

### Elements

**module**

The **BasicMath** module.

**radius**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: The radius of the arc.

**halfChord**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: Half of the chord length.

**chordMiddle**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description***: The mid point on the chord.

**bisector**

***I/O***: Input ***R/O:*** Required ***DataType:*** Vector object\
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
the origin will be computed.

**Note**: **GetArcOrigin** accepts the coordinates in whatever
coordinate system the data is in. When the coordinate system is set to
Geographic, **GetArcOrigin** is essentially working on a flat
(distorted) simple cylindrical projection plane, not on the spherical
surface of the earth.
