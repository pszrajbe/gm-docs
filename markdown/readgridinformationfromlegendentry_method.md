##### ReadGridInformationFromLegendEntry Method (RasterQuery - GeoMedia Grid) {#t380634 .heading5}

The ReadGridInformationFromLegendEntry method ascertains if a GeoMedia
legend entry is a GeoMedia Grid Raster and, if it is, source information
about the GeoMedia Grid legend is returned.

Legend Entries inside the GeoMedia legend window that have been created
using GeoMedia Grid have additional metadata attached to them.    This
additional metadata information is contained in the source information
returned by this method.

The metadata information stored in the GeoMedia legend entries created
by GeoMedia Grid are:

- [GMG_CONN - stores a string pointer to a connection name inside
  MFDatabase.]{#p34451807}
- [GMG_LAYERID - stores an identifier to an MFFeature in an
  MFStudyArea.]{#p34451808}
- [GMG_STUDYID - stores an identifier to an MFStudyArea inside an
  MFConnection object.]{#p34451809}

These values are in the returned RasterLayerSourceInformation object.

## Syntax {#p34451811 .heading2 fragmentid="5002"}

`object.ReadGridInformationFromLegendEntry(legendEntry, gridSupportObject)`{.monospace}

## Elements {#p34451813 .heading2 fragmentid="321635"}

*object*

Required. The
[RasterQuery](rasterquery_object.htm "RasterQuery Object (GeoMedia Grid)"){#h382941
.jumptemplate target="_self"} object.

*legendEntry*

Used to determine which GeoMedia legend entry is to be evaluated.

*gridSupportObject*

The
[MFDatabase](mfdatabase.htm "MFDatabase Object (GeoMedia Grid)"){#h382991
.jumptemplate target="_self"} object used to take the connection name
stored in the GeoMedia legend entry and translate it into a connection
identifier.  This method returns an exception if the LegendEntry is not
a legend entry created by GeoMedia Grid.

## Return Type {#p34451820 .heading2 fragmentid="267772"}

[RasterLayerSourceInformation](rasterlayersourceinformation_object.htm "RasterLayerSourceInformation Object (GeoMedia Grid)"){#h382943
.jumptemplate target="_self"}

## Remarks {#p34451822 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
