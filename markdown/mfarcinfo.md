### MFArcInfo Object (Keigan Grid) {#t382616 .heading3}

The MFArcInfo object is used to import and rasterize ARC/INFO coverages
created with the \"ungenerate\" command. These files must have the
extension \".ung.\"

The
[Contents](contents_kg_translatorlibs_mfarcinfoobject_p.htm "Contents Property (MFArcInfo - Keigan Grid)"){#h386033
.jumptemplate target="_self"} property, specifying whether the input
file contains closed polygon or line and point data, the
[GridSize](gridsize_kg_translatorlibs_mfarcinfoobject_p.htm "GridSize Property (MFArcInfo - Keigan Grid)"){#h386001
.jumptemplate target="_self"} property, defining the grid interval of
the resulting raster map, the
[FileName](filename_kg_translatorlibs_mfarcinfoobject_p.htm "FileName Property (MFArcInfo - Keigan Grid)"){#h386034
.jumptemplate target="_self"} property, naming the input file, and the
[East](east_kg_translatorlibs_mfarcinfoobject_p.htm "East Property (MFArcInfoEast Property (MFArcInfo - Keigan Grid)"){#h386035
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfarcinfoobject_p.htm "North Property (MFArcInfo - Keigan Grid)"){#h386036
.jumptemplate target="_self"},
[South](south_kg_translatorlibs_mfarcinfoobject_p.htm "South Property (MFArcInfo - Keigan Grid)"){#h386037
.jumptemplate target="_self"}, and
[West](west_kg_translatorlibs_mfarcinfoobject_p.htm "West Property (MFArcInfo - Keigan Grid)"){#h386038
.jumptemplate target="_self"} properties, defining the extent of the map
data to be imported, must all be defined. The
[East](east_kg_translatorlibs_mfarcinfoobject_p.htm "East Property (MFArcInfoEast Property (MFArcInfo - Keigan Grid)"){#h386035_2
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfarcinfoobject_p.htm "North Property (MFArcInfo - Keigan Grid)"){#h386036_2
.jumptemplate target="_self"},
[South](south_kg_translatorlibs_mfarcinfoobject_p.htm "South Property (MFArcInfo - Keigan Grid)"){#h386037_2
.jumptemplate target="_self"}, and
[West](west_kg_translatorlibs_mfarcinfoobject_p.htm "West Property (MFArcInfo - Keigan Grid)"){#h386038_2
.jumptemplate target="_self"} properties can be Latitude/Longitude
values, UTM meters, or X/Y coordinates, depending on the coordinate
system used by the input map.

## Properties {#p35370486 .heading2 fragmentid="900"}

- [[Contents](contents_kg_translatorlibs_mfarcinfoobject_p.htm "Contents Property (MFArcInfo - Keigan Grid)"){#h386033_2
  .jumptemplate target="_self"}]{#p35370487}
- [[East](east_kg_translatorlibs_mfarcinfoobject_p.htm "East Property (MFArcInfoEast Property (MFArcInfo - Keigan Grid)"){#h386035_3
  .jumptemplate target="_self"}]{#p35370488}
- [[FileName](filename_kg_translatorlibs_mfarcinfoobject_p.htm "FileName Property (MFArcInfo - Keigan Grid)"){#h386034_2
  .jumptemplate target="_self"}]{#p35370489}
- [[GridSize](gridsize_kg_translatorlibs_mfarcinfoobject_p.htm "GridSize Property (MFArcInfo - Keigan Grid)"){#h386001_2
  .jumptemplate target="_self"}]{#p35370490}
- [[North](north_kg_translatorlibs_mfarcinfoobject_p.htm "North Property (MFArcInfo - Keigan Grid)"){#h386036_3
  .jumptemplate target="_self"}]{#p35370491}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfarcinfoobject_p.htm "ProgressIndicator Property (MFArcInfo - Keigan Grid)"){#h386039
  .jumptemplate target="_self"}]{#p35370492}
- [[ResultMap](resultmap_kg_translatorlibs_mfarcinfoobject_p.htm "ResultMap Property (MFArcInfo - Keigan Grid)"){#h386008
  .jumptemplate target="_self"}]{#p35370493}
- [[South](south_kg_translatorlibs_mfarcinfoobject_p.htm "South Property (MFArcInfo - Keigan Grid)"){#h386037_3
  .jumptemplate target="_self"}]{#p35370494}
- [[West](west_kg_translatorlibs_mfarcinfoobject_p.htm "West Property (MFArcInfo - Keigan Grid)"){#h386038_3
  .jumptemplate target="_self"}]{#p35370495}

The properties of the MFArcInfo object provide the following information
and controls:

- [Specify whether the ARC/INFO ungenerate file contains polygon data or
  line and point data.]{#p35370497}
- [Specify the easternmost coordinate of the file to be
  imported.]{#p35370498}
- [Give the file name of the file to be imported.]{#p35370499}
- [Specify the grid interval of the resulting raster map.]{#p35370500}
- [Specify the northernmost coordinate of the file to be
  imported.]{#p35370501}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35370502}
- [Define the output map.]{#p35370503}
- [Specify the southernmost coordinate of the file to be
  imported.]{#p35370504}
- [Specify the westernmost coordinate of the file to be
  imported.]{#p35370505}

## Methods {#p35370506 .heading2 fragmentid="58763"}

- [[GetCoordinatesRange](getcoordinatesrange_kg_translatorlibs_mfarcinfoobject_m.htm "GetCoordinatesRange Method (MFArcInfo - Keigan Grid)"){#h386012
  .jumptemplate target="_self"}]{#p35370507}
- [[ImportMap](importmap_kg_translatorlibs_mfarcinfoobject_m.htm "ImportMap Method (MFArcInfo - Keigan Grid)"){#h386013
  .jumptemplate target="_self"}]{#p35370508}

The methods of the MFArcInfo object provide the following controls and
information:

- [Return the coordinates defining the extent of the input
  map.]{#p35370510}
- [Translate a file in ARC/INFO ungenerate (.ung) format, rasterizing
  the data and producing a file in .*mfm* format.]{#p35370511}

## Remarks {#p35370512 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
