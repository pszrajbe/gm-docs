# GetGeoTIFFInfo Method

### Description

The **GetGeoTIFFInfo** method returns a **Matrix** object, positional
matrix, and a **CoordSystem** object for image files that support
geo-tiff packets.

### Syntax

object.**GetGeoTIFFInfo(*lplpDisplayMatrix, pvPosition,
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
