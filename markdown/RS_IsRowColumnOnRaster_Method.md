# IsRowColumnOnRaster Method

### Description

The **IsRowColumnOnRaster** method determines whether a specified row
and column lie on the raster.

### Syntax

object.**IsRowColumnOnRaster(*rasterRow, rasterColumn,isOnRaster*)**

### Elements

**object**

Required. The **RasterPropertiesService** object.

**rasterRow**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description***: A long defining the row on the raster that the point
resides.

**rasterColumn**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description***: A long defining the column on the raster that the
point resides.

**isOnRaster**

***I/O***: Output ***R/O:*** Required ***DataType:*** Boolean\
***Description***: A boolean that returns **True** is the given row and
column are contained on the raster and **False** if the row and column
lie outside the area of the raster.

### Remarks
