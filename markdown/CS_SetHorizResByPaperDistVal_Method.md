# SetHorizResByPaperDistVal Method

### Description

The **SetHorizResByPaperDistVal** method specifies the horizontal
storage resolution as a distance on the paper map. This method requires
the magnitude of the linear distance and the linear unit of measure name
as inputs. This form mimics the natural language describing data
resolution (accuracy), such as the expression "a 100th of an inch
resolution (resolution of my digitizer board)", where 0.01 would be the
magnitude and \"in\" would be the unit.

### Syntax

object.**SetHorizResByPaperDistVal(*MagnitudeVal, UnitStr*)**

### Elements

**object**

Required. The **CoordSystem** object.

**MagnitudeVal**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Magnitude of the linear distance. This value must be
greater than 0.0.

**UnitStr**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of any valid linear unit of measure (such as
inches).

### Remarks

For projected and geographic storage types, horizontal resolution
directly affects the (uniform) scaling of X, Y-storage dimensions. For a
geocentric storage type, horizontal resolution directly affects the
(uniform) scaling of X, Y, and Z -storage dimensions.

Changing the storage resolution after coordinate data has been collected
for persistent storage invalidates subsequent coordinate system
operations and many operations dependent on the coordinate system (such
as measurement).
