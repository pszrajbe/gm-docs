### ZIRFL Object (GeoMedia Grid) {#t382911 .heading3}

Importing data sources into GeoMedia Grid programmatically requires two
steps. The first step makes use of the GeoMedia Grid translator objects.
 These objects convert data sources to an MFM format.  The second step
makes use of the GeoMedia Grid information objects.  These objects
extract geo-referencing information from a data source.

The Import File(s) and Export to File commands found in GeoMedia Grid
Version 06.01.00 were designed to import and export raster/point-based
data sources. However, these commands had a number of limitations.
Specifically:

- [The Import File(s) command in GeoMedia Grid Version 06.01.00 could
  not effectively interpret GeoTIFF or Intergraph GRD formatted files;
  nor could this command interpret file formats such as ECW, MrSID, or
  NITF.]{#p35429855}
- [The Export to File command in GeoMedia Grid Version 06.01.00 could
  not output GeoTIFF files.]{#p35429856}

The ZIRFL Translator provides GeoMedia Grid software developers with an
interface for: importing data formats that are supported by ZIRFL into
the GeoMedia Grid MFM format, and exporting GeoMedia Grid layers in MFM
format to TIFF.  The ZIRFL Translator library outputs only TIFF files.
If a GeoTIFF file is required, this is done in combination with the
ZIRFL Translator Information library.

## Properties {#p35429858 .heading2 fragmentid="900"}

- [[FileName](filename_property_gg_translatorlibs_zirflobject.htm "FileName Property (ZIRFL - GeoMedia Grid)"){#h386471
  .jumptemplate target="_self"}]{#p35429859}
- [[SourceMap](sourcemap_property.htm "SourceMap Property (ZIRFL - GeoMedia Grid)"){#h386472
  .jumptemplate target="_self"}]{#p35429860}
- [[ResultMap](resultmap_property_gg_translatorlibs_zirflobject.htm "ResultMap Property (ZIRFL - GeoMedia Grid)"){#h386473
  .jumptemplate target="_self"}]{#p35429861}
- [[ProgressIndicator](progressindicator_property_gg_translatorlibs_zirflobject.htm "ProgressIndicator Property (ZIRFL - GeoMedia Grid)"){#h386474
  .jumptemplate target="_self"}]{#p35429862}

The properties of the ZIRFL object provide the following information:

- [The file path and file name.]{#p35429864}
- [The map layer.]{#p35429865}
- [The output map object.]{#p35429866}
- [The progress of the image translation.]{#p35429867}

## Methods {#p35429868 .heading2 fragmentid="58763"}

- [[ImportMap
  Method](importmap_method.htm "ImportMap Method (ZIRFL - GeoMedia Grid)"){#h386475
  .jumptemplate target="_self"}]{#p35429869}
- [[ExportMap
  Method](exportmap_method.htm "ExportMap Method (ZIRFL - GeoMedia Grid)"){#h386476
  .jumptemplate target="_self"}]{#p35429870}

The methods of the ZIRFL object:

- [Read information from the file specified in the FileName
  property.]{#p35429872}
- [Export the MFMap in the SourceMap property.]{#p35429873}

## Remarks {#p35429874 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
