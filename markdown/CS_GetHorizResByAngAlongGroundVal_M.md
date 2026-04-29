# GetHorizResByAngAlongGroundVal Method

### Description

The **GetHorizResByAngAlongGroundVal** method returns the horizontal
resolution as an angle along the surface of the unscaled ellipsoidal
model of the Earth ("Ground"). The resolution is returned as two
components: magnitude and unit. This form mimics the natural language
describing data resolution (accuracy), such as the expression "a
thousandth of an arc second resolution", where 0.001 would be the
magnitude and \"sec\" would be the unit.

### Syntax

object.**GetHorizResByAngAlongGroundVal(*lpMagnitudeVal, lpUnitStr*)**

### Elements

**object**

Required. The **CoordSystem** object.

**pMagnitudeVal**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Magnitude of the horizontal resolution.

**pUnitStr**

***I/O:*** Output ***R/O:*** Required ***DataType:*** String\
***Description:*** Unit component of resolution.

### Remarks
