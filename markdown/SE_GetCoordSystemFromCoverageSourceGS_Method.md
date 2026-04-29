# GetCoordSystemFromCoverageSource Method

### Description

The **GetCoordSystemFromCoverageSource** method returns a coordinate
system object that corresponds to the coordinate system of the given
coverage source.

### Syntax

object.**GetCoordSystemFromCoverageSource(*coverageSource*)**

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

***DataType***: **CoordSystem**\
***Description***: The coordinate system object that corresponds to the
coordinate system of the specified coverage source.

### Remarks

The following raster types are supported: GeoTIFF, GeoTIE, USGS DOQ,
MilFormat (NITF, ADRG), and non-GML Geo-JPEG2000.

If GeoTIFF tags are present, they are used to generate a coordinate
system before anything else. This should only be a factor when a source
contains GeoTIFF tags and a GeoTIE packet. In the vast majority of
cases, only a single set of georeferencing information is available in
any single source.

The following elevation sources are supported:

- Current standard USGS 7.5 x 7.5-minute SDTS (filenameCEL0.DDF)
- Current standard USGS 1 x 1-degree DEM data record (filename.DEM)
- Any other valid USGS elevation data file in either of these formats
- Current standard NIMA DTED Level 0 (filename.DT0), Level 1
  (filename.DT1), and Level 2 (filename.DT2)

Intergraph elevation files do not contain coordinate system information.

If the given coverage source does not contain coordinate system
information or if an error occurs, an error is returned.
