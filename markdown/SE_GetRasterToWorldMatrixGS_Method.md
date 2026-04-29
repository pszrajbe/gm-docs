# GetRasterToWorldMatrix Method

### Description

The **GetRasterToWorldMatrix** method returns a 4x4 Affine matrix from
the specified coverage source.

### Syntax

object.**GetRasterToWorldMatrix(*coverageSource*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**coverageSource**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The coverage source, which can be a raster file, an
elevation file, or a moniker. A filename can be a local file on disk or
one specified by a UNC path. Interpretation of a moniker is performed by
lower-level software and not this service. For example, monikers are
used for the following sources: TerraShare, Oracle GeoRaster, WMS, and
WMTS. For the appropriate syntax for a moniker, refer to the
documentation for that system.

### Return Value

***DataType***: **Matrix**\
***Description***: The transform from pixel coordinates to world
coordinates in the coordinate system of the coverage source. The
coordinate system for a coverage source can be obtained using the
**GetCoordSystemFromCoverageSource** method.

### Remarks

This method is primarily used for rasters (filename or moniker).

For all rasters, except NITF, this method first looks for a matrix
contained in the coverage source. If one cannot be found in the source,
it looks for a world file. For NITF, the precision available in world
files is greater than the internal fields, so world files are checked
first.

If the given coverage source does not have a 4x4 Affine matrix or an
error occurs, an error is returned.
