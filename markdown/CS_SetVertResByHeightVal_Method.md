# SetVertResByHeightVal Method

### Description

The **SetVertResByHeightVal** method specifies the vertical storage
resolution in reference to a height value. This method requires the
magnitude of the height value and the linear unit of measure name as
inputs. This form mimics the natural language describing data resolution
(accuracy), such as the expression "a tenth of a meter resolution for
the storage of my heights", where 0.1 would be the magnitude and \"m\"
would be the unit.

### Syntax

object.**SetVertResByHeightVal(*MagnitudeVal, UnitStr*)**

### Elements

**object**

Required. The **CoordSystem** object.

**MagnitudeVal**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Magnitude of the height value. This value should be
greater than 0.0.

**UnitStr**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of any valid linear unit of measure (such as
meters).

### Remarks

For coordinate systems with projected or geographic base storage types,
the vertical resolution directly affects the scaling of the Z-storage
dimension. For a coordinate system with a geocentric base storage type,
the vertical resolution does not directly affect the scaling of the
Z-storage dimension. Instead, it indicates the accuracy/resolution of
the heights generated from geocentric (X, Y, and Z) data locations.

Changing the storage resolution after coordinate data has been collected
for persistent storage invalidates subsequent coordinate system
operations and many operations dependent on the coordinate system (such
as measurement).
