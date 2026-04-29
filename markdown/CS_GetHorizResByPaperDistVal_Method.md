# GetHorizResByPaperDistVal Method

### Description

The **GetHorizResByPaperDistVal** method returns the horizontal
resolution in reference to a distance on the paper plane scaled from the
projection plane which models the surface of the Earth. The resolution
is returned as two components: magnitude and unit. This form mimics the
natural language describing data resolution (accuracy), such as the
expression "a 100th of an inch resolution (resolution of my digitizer
board)", where 0.01 would be the magnitude and \"in\" would be the unit.

### Syntax

object.**GetHorizResByPaperDistVal(*pMagnitudeVal, pUnitStr*)**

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
