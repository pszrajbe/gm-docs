# GetPositionInfo Method

### Description

The **GetPositionInfo** method sets the mode in which to calculate
position information. This method returns a **Matrix** object, a
positional matrix, and a **CoordSystem** object for the image.

### Syntax

object.**GetPositionInfo(*positionMode, lplpDisplayMatrix, pvPosition,
lplpCoordSystem*)**

### Elements

**object**

Required. The **RasterPropertiesService** object.

**positionMode**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description***: A Long value designating the mode used to determine
the position information for the image. This value must be one of the
Image Position Constants.

[![](list.gif){border="0" width="12"
height="11"}](RS_untitled00000111.htm) Select to display values for this
argument.

**lplpDisplayMatrix**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** The **Matrix** object containing the transformation
matrix values.

**pvPosition**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of image position values (in window units).

**lplpCoordSystem**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** The **CoordSystem** object associated with the image.

### Remarks
