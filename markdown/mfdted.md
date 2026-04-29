### MFDted Object (Keigan Grid) {#t382694 .heading3}

A DTED (Digital Terrain Elevation Data)file is a data file of terrain
heights, in a format specified and used by the US Department of Defense.
DTED Level 0, 1, and 2 files are designated by file extensions .dt0,
dt1, and dt2. These files represent 1-degree by 1-degree extents,
defined by whole degree latitude and longitude lines, with terrain
elevation information expressed in meters.

When a DTED is imported, a map geometry is generated based on the
latitude and longitude coordinates specified in the input file.

To translate a file from .DTED format to .mfm format using the
[ImportMap](importmap_kg_translatorlibs_mfdemobject_m.htm "ImportMap Method (MFDem - Keigan Grid)"){#h386139
.jumptemplate target="_self"} method, the
[FileName](filename_gg_translatorlibs_mfdeminfoobject_p.htm "FileName Property (MFDemInfo - GeoMedia Grid)"){#h383322
.jumptemplate target="_self"} property must be defined.

## Properties {#p35380756 .heading2 fragmentid="900"}

- [[FileName](filename_gg_translatorlibs_mfdtedinfoobject_p.htm "FileName Property (MFDtedInfo - GeoMedia Grid)"){#h386147
  .jumptemplate target="_self"}]{#p35380757}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfdtedobject_p.htm "ProgressIndicator Property (MFDted - Keigan Grid)"){#h386148
  .jumptemplate target="_self"}]{#p35380758}
- [[ResultMap](resultmap_kg_translatorlibs_mfdtedobject_p.htm "ResultMap Property (MFDted - Keigan Grid)"){#h386149
  .jumptemplate target="_self"}]{#p35380759}

The properties of the MFDted object provide the following information
and controls:

- [Give the name of the file to be imported.]{#p35380761}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35380762}
- [Define the output map.]{#p35380763}

## Methods {#p35380764 .heading2 fragmentid="58763"}

- [[ImportMap](importmap_kg_translatorlibs_mfdtedobject_m.htm "ImportMap Method (MFDted - Keigan Grid)"){#h386150
  .jumptemplate target="_self"}]{#p35380765}

The methods of the MFDted object provide the following controls and
information:

- [Translate a DTED file, producing a file in .mfm format.]{#p35380767}

## Remarks {#p35380768 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
