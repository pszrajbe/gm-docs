# GetMatrixByHeaderTransformation Method

### Description

The **GetMatrixByHeaderTransformation** method calculates the proper
display matrix and range to correctly display the image by using the
original transformation matrix from the header of the INGR-type image
files.

This **GetMatrixByHeaderTransformation** method allows the user to
provide the necessary conversion factors for correctly interpreting the
header based on the *MU/SU/PU* (Master Units/Sub Units/Positional Units)
ratios of the raster as it was originally placed. It also allows for a
conversion factor that is used to convert the values from the original
units to meters. By using these conversion factors, the image will be
positioned and scaled correctly when displayed in GeoMedia. The method
returns a variant array for the range and a Matrix object for the
display matrix.

If you do not wish to affect the values of the display matrix, then use
1 as the values for SUperMU, PUperSu, and 1.0 for conversionFactor.

### Syntax

object.**GetMatrixByHeaderTransformation(*SUperMU, PUperSU,
conversionFactor, lplpDisplayMatrix, pvRange*)**

### Elements

**object**

Required. The **RasterPropertiesService** object.

**SUperMU**

***I/O***: Input ***R/O:*** Required ***DataType:*** long\
***Description:*** The subunits per master unit to use in converting the
values of the transformation matrix in the header of the image to the
original position and scale. Can be set to 1 is no conversion is wanted.

**PUperSU**

***I/O***: Input ***R/O:*** Required ***DataType:*** long\
***Description:*** The positional units per subunit to use in converting
the values of the transformation matrix in the header of the image to
the original position and scale. Can be set to 1 is not conversion is
wanted

**conversionFactor**

***I/O***: Input ***R/O:*** Required ***DataType:*** double\
***Description:*** The unit\'s conversion factor (such as 2.54 for
centimeters to inches) for converting the original units of the image
transformation matrix to meters. Can be set to 1.0 is no conversion is
wanted.

**lplpDisplayMatrix**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** A **Matrix** object containing the transformation
matrix values.

**pvRange**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array containing the range values.

### Remarks

To place a file by its header transformation, the file must be an
INGR-type file and it must have a valid header transformation. If the
INGR-supported image also has a geo-tie-packet, the display matrix can
be generated using the [**GetGeoTieInfo**](RS_GetGeoTieInfo_Method.htm)
method.
