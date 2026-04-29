# GetGeoTieInfo Method

### Description

The **GetGeoTieInfo** method returns a **Matrix** object, positional
matrix, and a **CoordSystem** object for INGR-format image files that
support geo-tie packets (type 2, 27, 28, 29, 30, 31, 65, and so forth).

### Syntax

object.**GetGeoTieInfo(*lplpDisplayMatrix, pvPosition,
lplpCoordSystem*)**

### Elements

**object**

Required. The **RasterPropertiesService** object.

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

Image placement is relative to nonprojected longitude and latitude based
on the WGS84 geodetic datum.
