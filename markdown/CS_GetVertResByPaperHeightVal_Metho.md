# GetVertResByPaperHeightVal Method

### Description

The **GetVertResByPaperHeightVal** method returns the vertical
resolution in reference to a height above the paper plane scaled from
the projection plane which models the surface of the Earth. The
resolution is returned as two components: magnitude and unit. This form
mimics the natural language describing data resolution (accuracy), such
as the expression "a thousandth of an inch resolution for the storage of
my paper heights", where 0.001 would be the magnitude and \"in\" would
be the unit.

### Syntax

object.**GetVertResByPaperHeightVal(*pMagnitudeVal, pUnitStr*)**

### Elements

**object**

Required. The **CoordSystem** object.

**pMagnitudeVal**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Magnitude of the vertical resolution.

**pUnitStr**

***I/O:*** Output ***R/O:*** Required ***DataType:*** String\
***Description:*** Unit component of resolution.

### Remarks

For coordinate systems with projected or geographic base storage types,
the vertical resolution directly affects the scaling of the Z-storage
dimension. For a coordinate system with a geocentric base storage type,
the vertical resolution does not directly affect the scaling of the
Z-storage dimension. Instead, it is an indicator of the
accuracy/resolution of the heights generated from geocentric (X, Y, and
Z) data locations.
