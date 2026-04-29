# GetRasterPolygon Method

### Description

The **GetRasterPolygon** method creates and returns a
**PolygonGeometry** object for the raster image associated with the
**RasterGeometry** object. This method requires that a filename and a
display matrix are already assigned to the object. The
**PolygonGeometry** object will have the last point equal to the first
point.

### Syntax

object.**GetRasterPolygon**

### Elements

**object**

Required. The **RasterGeometry** object.

### Return Value

***DataType:*** PolygonGeometry object\
***Description:*** A **PolygonGeometry** object describing the perimeter
of the raster image.

### Remarks
