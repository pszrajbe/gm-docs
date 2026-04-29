# GetMatrixByScaleAndOrigin Method

### Description

The **GetMatrixByScaleAndOrigin** method generates and returns a
**Matrix** object and a range matrix for an image based on two input
points.

### Syntax

object.**GetMatrixByScaleAndOrigin(*dX1, dY1, dX2, dY2,
lplpDisplayMatrix, pvRange*)**

### Elements

**object**

Required. The **RasterPropertiesService** object.

**dX1**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The X coordinate value for the first point.

**dY1**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Y coordinate value for the first point.

**dX2**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The X coordinate value for the second point.

**dY2**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Y coordinate value for the second point.

**lplpDisplayMatrix**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** A **Matrix** object containing the transformation
matrix values.

**pvRange**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of range values (in window units). These
values are the extents of the image\'s bounding polygon.

### Remarks
