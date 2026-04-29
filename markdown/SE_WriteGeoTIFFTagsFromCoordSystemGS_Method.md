# WriteGeoTIFFTagsFromCoordSystem Method

### Description

The **WriteGeoTIFFTagsFromCoordSystem** method writes GeoTIFF tags into
the header of the specified *TIFF* file that represents the given
coordinate system and matrix.

### Syntax

object.**WriteGeoTIFFTagsFromCoordSystem(*TIFFRasterFilename,
pCoordSystem, pMatrix, bCreateWorldFile, bReplaceExistingTags*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**TIFFRasterFilename**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The specified raster filename, which must be a *TIFF*
file. If not, the method fails and returns an error.

**pCoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: **CoordSystem**\
***Description***: The given coordinate system.

**pMatrix**

***I/O***: Input ***R/O***: Required ***DataType***: **Matrix**\
***Description***: The given matrix.

**bCreateWorldFile**

***I/O***: Input ***R/O***: Required ***DataType***: BOOL\
***Description***: If True, a world file is also written for the
specified *TIFF* file. If False, a world file is not written. A world
file is an industry-standard method for writing georeferencing
information to an external file. Unlike GeoTIFF tags, this information
does not include coordinate system information. The world file has the
same filename as the *TIFF* file, but with a *.tfw* extension.

**bReplaceExistingTags**

***I/O***: Input ***R/O***: Required ***DataType***: BOOL\
***Description***: If True, any existing GeoTIFF tags are replaced with
a new set of tags. If False, the method fails if existing GeoTIFF tags
are found.

### Return Value

None

### Remarks

If the GeoTIFF tags could not be written to the specified raster file,
if the given coordinate system could not be represented by GeoTIFF tags,
or if an error occurs, an error is returned.
