# GetHorizResByGroundDistVal Method

### Description

The **GetHorizResByGroundDistVal** method returns the horizontal
resolution as a distance on the unscaled projection plane which models
the surface of the Earth ("Ground distance"). The resolution is returned
as two components: magnitude and unit. This form mimics the natural
language describing data resolution (accuracy), such as the expression
"half a centimeter resolution", where 0.5 would be the magnitude and
\"cm\" would be the unit.

### Syntax

object.**GetHorizResByGroundDistVal(*pMagnitudeVal, pUnitStr*)**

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
