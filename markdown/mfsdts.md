### MFSdts Object (Keigan Grid) {#t382806 .heading3}

The MFSdts object translates raster map data in SDTS format, creating as
output a file with the same data content in .mfm format.

The American National Standards Instutes SDTS (Spatial Data Transfer
Standard) is a mechanism for transmitting spatial data between
dissimilar computer platforms and software packages. The standard
defines a non-proprietary format for packaging raster or vector spatial
data with attributes, metadata, a data quality report, and (usually) a
data dictionary.

The MFSdts object makes use of the FIPS 123 Function Library, freely
available from the USGS.

Seven files must be present in order to successfully import raster data
in SDTS format:

- [\*\*\*\*iden.ddf (identification file)]{#p35396768}
- [\*\*\*\*iref.ddf (internal spatial reference file)]{#p35396769}
- [\*\*\*\*xref.ddf (external spatial reference file)]{#p35396770}
- [\*\*\*\*spdm.ddf (spatial domain file)]{#p35396771}
- [\*\*\*\*ldef.ddf (layer definition file)]{#p35396772}
- [\*\*\*\*rsdf.ddf (raster definition file)]{#p35396773}
- [\*\*\*\*ce10.ddf (raster data file)]{#p35396774}

where the characters \"`****`{.monospace}\" are place holders for the
first four characters of the file names which are common to all files in
a set.

The USGS (United State Geologic Survey) is currently in the process of
converting its data holdings to SDTS format.

In order to translate data from SDTS format to .*mfm* format using the
[ImportMap](importmap_kg_translatorlibs_mfsdtsobject_m.htm "ImportMap Method (MFSdts - Keigan Grid)"){#h386316
.jumptemplate target="_self"} method, the
[FileName](filename_kg_translatorlibs_mfsdtsobject_p.htm "FileName Property (MFSdts - Keigan Grid)"){#h386317
.jumptemplate target="_self"} property must be defined.

## Properties {#p35396778 .heading2 fragmentid="900"}

- [[FileName](filename_kg_translatorlibs_mfsdtsobject_p.htm "FileName Property (MFSdts - Keigan Grid)"){#h386317_2
  .jumptemplate target="_self"}]{#p35396779}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfsdtsobject_p.htm "ProgressIndicator Property (MFSdts - Keigan Grid)"){#h386318
  .jumptemplate target="_self"}]{#p35396780}
- [[ResultMap](resultmap_kg_translatorlibs_mfsdtsobject_p.htm "ResultMap Property (MFSdts - Keigan Grid)"){#h386319
  .jumptemplate target="_self"}]{#p35396781}

The properties of the MFSdts object provide the following information
and controls:

- [Give the name of the file to be imported.]{#p35396783}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35396784}
- [Define the output map.]{#p35396785}

## Methods {#p35396786 .heading2 fragmentid="58763"}

- [[ImportMap](importmap_kg_translatorlibs_mfsdtsobject_m.htm "ImportMap Method (MFSdts - Keigan Grid)"){#h386316_2
  .jumptemplate target="_self"}]{#p35396787}

The methods of the MFSdts object provide the following controls and
information:

- [Translate a raster map file encoded in SDTS format, producing a file
  in .mfm format.]{#p35396789}

## Remarks {#p35396790 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
