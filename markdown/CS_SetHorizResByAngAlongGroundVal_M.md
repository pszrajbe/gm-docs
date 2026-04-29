# SetHorizResByAngAlongGroundVal Method

### Description

The **SetHorizResByAngAlongGroundVal** method specifies the horizontal
storage resolution as an angle along the surface of the unscaled
ellipsoidal model of the Earth ("Ground"). This method requires the
magnitude of the angular distance and the unit name as inputs. This form
mimics the natural language describing data resolution (accuracy), such
as the expression "a thousandth of an arc second resolution", where
0.001 would be the magnitude and \"sec\" would be the unit.

### Syntax

object.**SetHorizResByAngAlongGroundVal(*MagnitudeVal, UnitStr)***

### Elements

**object**

Required. The **CoordSystem** object.

**MagnitudeVal**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Magnitude of the angular distance. This value must be
greater than 0.0.

**UnitStr**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Stringe\
***Description:*** Name for valid angular unit of measure (such as deg).

### Remarks

For projected and geographic storage types, horizontal resolution
directly affects the (uniform) scaling of X, Y-storage dimensions. For a
geocentric storage type, horizontal resolution directly affects the
(uniform) scaling of X, Y, and Z -storage dimensions.

Changing the storage resolution after coordinate data has been collected
for persistent storage invalidates subsequent coordinate system
operations and many operations dependent on the coordinate system (such
as measurement).
