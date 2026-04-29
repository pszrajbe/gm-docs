### ZIRFLInfo Object (GeoMedia Grid) {#t380953 .heading3}

#  {#p34898676 .heading1 fragmentid="1"}

Importing data sources into GeoMedia Grid programmatically requires two
steps. The first step makes use of the GeoMedia Grid translator objects.
 These objects convert data sources to an MFM format.  The second step
makes use of the GeoMedia Grid information objects.  These objects
extract geo-referencing information.

The ZIRFLInfo object allows developers to get geo-referencing
information for images translated through the ZIRFL translator object.
 This information includes coordinate systems, maximum bounding
footprints, cell resolutions, and transformation matrices.  With this
information, a developer or the client-side import wizard will know
where the imported data should be placed spatially, and how it should be
contained within a Study Area.

In addition to the standard functionality of these information
libraries, the ZIRFLInfo object also has the ability to encode
geo-referencing information.  Encoding is currently limited to TIFF
images.

## Properties {#p34898680 .heading2 fragmentid="900"}

- [[CoordSystem](coordsystem_property.htm "CoordSystem Property (ZIRFLInfo - GeoMedia Grid)"){#h383479
  .jumptemplate target="_self"}]{#p34898681}
- [[ElevationUnits](elevationunits_property_gg_translatorlibs_zirflinfoobject.htm "ElevationUnits Property (ZIRFLInfo - GeoMedia Grid)"){#h383480
  .jumptemplate target="_self"}]{#p34898682}
- [[Filename](filename_property_gg_translatorlibs_zirflinfoobject.htm "FileName Property (ZIRFLInfo - GeoMedia Grid)"){#h383481
  .jumptemplate target="_self"}]{#p34898683}
- [[ExternalCSFilename](externalcsfilename_property.htm "ExternalCSFilename Property (ZIRFLInfo - GeoMedia Grid)"){#h383482
  .jumptemplate target="_self"}]{#p34898684}
- [[WestExtent](westextent_property.htm "WestExtent Property (ZIRFLInfo - GeoMedia Grid)"){#h383483
  .jumptemplate target="_self"}]{#p34898685}
- [[NorthExtent](northextent_property.htm "NorthExtent Property (ZIRFLInfo - GeoMedia Grid)"){#h383484
  .jumptemplate target="_self"}]{#p34898686}
- [[SouthExtent](southextent_property.htm "SouthExtent Property (ZIRFLInfo - GeoMedia Grid)"){#h383485
  .jumptemplate target="_self"}]{#p34898687}
- [[XCellResolution](xcellresolution_property.htm "XCellResolution Property (ZIRFLInfo - GeoMedia Grid)"){#h383486
  .jumptemplate target="_self"}]{#p34898688}
- [[YCellResolution](ycellresolution_property.htm "YCellResolution Property (ZIRFLInfo - GeoMedia Grid)"){#h383487
  .jumptemplate target="_self"}]{#p34898689}

The properties of the ZIRFL Information object provide the following
information and controls:

- [The coordinate system of a file being encoded or a file being
  decoded.]{#p34898691}
- [What the cell values represent.]{#p34898692}
- [The name and location of the file from which coordinate system
  information will be extracted or to which coordinate system
  information will be written.]{#p34898693}
- [The name and location of the external coordinate system
  file.]{#p34898694}
- [The northern-most and southern-most y coordinate.]{#p34898695}
- [The northern-most and southern-most x coordinate.]{#p34898696}
- [An X Cell spacing and a GeoMedia Unit ID.]{#p34898697}
- [A Y Cell spacing and a GeoMedia Unit ID.]{#p34898698}

## Methods {#p34898699 .heading2 fragmentid="58763"}

- [[GetGeoReferenceInformation](getgeoreferenceinformation_method.htm "GetGeoReferenceInformation Method (ZIRFLInfo - GeoMedia Grid)"){#h383488
  .jumptemplate target="_self"}]{#p34898700}
- [[SetGeoReferenceInformation](setgeoreferenceinformation_method.htm "SetGeoReferenceInformation Method (ZIRFLInfo - GeoMedia Grid)"){#h383489
  .jumptemplate target="_self"}]{#p34898701}

The methods of the ZIRFL Information object provide the following
information and controls:

- [Reads geo-referencing content from a raster file.]{#p34898703}
- [Writes geo-referencing information to a TIFF file.]{#p34898704}

## Remarks {#p34898705 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
