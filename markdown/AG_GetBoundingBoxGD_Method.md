# GetBoundingBox Method

### Description

The **GetBoundingBox** method is used to return the bounding box of the
area covered by the dataset. The box is orthogonal to the coordinate
system of the dataset, and the values are returned by the four
parameters of the method. The values of the parameters will be expressed
using the coordinate system of the dataset.

### Syntax

object.**GetBoundingBox(*xMin, YMin, xMax, yMax*)**

### Elements

**object**

Required. The **GeocodingDataset** object.

**xMin**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: The minimum X coordinate of the range box.

**YMin**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: The minimum Y coordinate of the range box.

**xMax**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: The maximum X coordinate of the range box.

**YMax**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: The maximum Y coordinate of the range box.
