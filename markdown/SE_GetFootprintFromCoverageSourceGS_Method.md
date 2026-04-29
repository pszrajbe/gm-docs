# GetFootprintFromCoverageSource Method

### Description

The **GetFootprintFromCoverageSource** method returns four points that
define the footprint of the specified coverage.

### Syntax

object.**GetFootprintFromCoverageSource(*coverageSource,
bTransformFootprint*)**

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

**bTransformFootprint**

***I/O***: Input ***R/O***: Required ***DataType***: BOOL\
***Description***: If True, the points of the footprint are in world
coordinates and in the coordinate system of the coverage source. If
False, the points of the footprints will be untransformed. A setting of
False is only used with elevation sources.

### Return Value

***DataType***: VARIANT\
***Description***: The coordinates of the footprint are in world
coordinates in the coordinate system of the coverage source unless
*bTransformFootprint* is FALSE. The points in the footprint of the
specified coverage source are returned as a VARIANT array of 8 doubles
in the following order: SWX, SWY, NWX, NWY, NEX, NEY, SEX, SEY (N =
North, S = South, E = East, W = West).

### Remarks

If a footprint cannot be returned for the specified coverage source or
an error occurs, an error is returned.
