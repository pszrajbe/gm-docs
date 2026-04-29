### MFBNA Object (Keigan Grid) {#t382669 .heading3}

The MFBNA object is used to import and rasterize \"Boundary files\"
(also known as Geographic files) created by Atlas MapMaker™, Atlas Pro™,
or ARC/INFO™ (using the arcatlas command). Boundary files are stored as
ASCII text and can be opened and viewed using any text editor. Boundary
files consist of information about map boundaries for polygon objects
(areas, lines and points). In addition to coordinates used to
geographically reference the map, boundary files may contain a primary
key associated with each polygon. Boundary files must have the extension
\".bna.\"

The
[GridSize](gridsize_kg_translatorlibs_mfbnaobject_p.htm "GridSize Property (MFBNA - Keigan Grid)"){#h386112
.jumptemplate target="_self"} property, defining the grid interval of
the resulting raster map, the
[FileName](filename_kg_translatorlibs_mfbnaobject_p.htm "FileName Property (MFBNA - Keigan Grid)"){#h386113
.jumptemplate target="_self"} property, naming the input file, and the
[East](east_kg_translatorlibs_mfbnaobject_p.htm "East Property (MFBNA - Keigan Grid)"){#h386114
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfbnaobject_p.htm "North Property (MFBNA - Keigan Grid)"){#h386115
.jumptemplate target="_self"},
[South](south_kg_translatorlibs_mfbnaobject_p.htm "South Property (MFBNA - Keigan Grid)"){#h386116
.jumptemplate target="_self"}, and
[West](west_kg_translatorlibs_mfbnaobject_p.htm "West Property (MFBNA - Keigan Grid)"){#h386117
.jumptemplate target="_self"} properties, defining the extent of the map
data to be imported, must all be defined. The
[East](east_kg_translatorlibs_mfbnaobject_p.htm "East Property (MFBNA - Keigan Grid)"){#h386114_2
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfbnaobject_p.htm "North Property (MFBNA - Keigan Grid)"){#h386115_2
.jumptemplate target="_self"},
[South](south_kg_translatorlibs_mfbnaobject_p.htm "South Property (MFBNA - Keigan Grid)"){#h386116_2
.jumptemplate target="_self"}, and
[West](west_kg_translatorlibs_mfbnaobject_p.htm "West Property (MFBNA - Keigan Grid)"){#h386117_2
.jumptemplate target="_self"} properties can be Latitude/Longitude
values or X/Y coordinates, depending on the coordinate system used by
the input map.

## Properties {#p35378608 .heading2 fragmentid="900"}

- [[East](east_kg_translatorlibs_mfbnaobject_p.htm "East Property (MFBNA - Keigan Grid)"){#h386114_3
  .jumptemplate target="_self"}]{#p35378609}
- [[FileName](filename_kg_translatorlibs_mfbnaobject_p.htm "FileName Property (MFBNA - Keigan Grid)"){#h386113_2
  .jumptemplate target="_self"}]{#p35378610}
- [[GridSize](gridsize_kg_translatorlibs_mfbnaobject_p.htm "GridSize Property (MFBNA - Keigan Grid)"){#h386112_2
  .jumptemplate target="_self"}]{#p35378611}
- [[GridUnits](gridunits.htm "GridUnits Property (MFBNA - Keigan Grid)"){#h386118
  .jumptemplate target="_self"}]{#p35378612}
- [[North](north_kg_translatorlibs_mfbnaobject_p.htm "North Property (MFBNA - Keigan Grid)"){#h386115_3
  .jumptemplate target="_self"}]{#p35378613}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfbnaobject_p.htm "ProgressIndicator Property (MFBNA - Keigan Grid)"){#h386119
  .jumptemplate target="_self"}]{#p35378614}
- [[ResultMap](resultmap_kg_translatorlibs_mfbnaobject_p.htm "ResultMap Property (MFBNA - Keigan Grid)"){#h386120
  .jumptemplate target="_self"}]{#p35378615}
- [[South](south_kg_translatorlibs_mfbnaobject_p.htm "South Property (MFBNA - Keigan Grid)"){#h386116_3
  .jumptemplate target="_self"}]{#p35378616}
- [[UniqueObjects](uniqueobjects.htm "UniqueObjects Property (MFBNA - Keigan Grid)"){#h386121
  .jumptemplate target="_self"}]{#p35378617}
- [[UsePrimaryKey](useprimarykey.htm "UsePrimaryKey Property (MFBNA - Keigan Grid)"){#h386122
  .jumptemplate target="_self"}]{#p35378618}
- [[West](west_kg_translatorlibs_mfbnaobject_p.htm "West Property (MFBNA - Keigan Grid)"){#h386117_3
  .jumptemplate target="_self"}]{#p35378619}

The properties of the MFBNA object provide the following information and
controls:

- [Specify the easternmost coordinate of the file to be
  imported.]{#p35378621}
- [Give the file name of the file to be imported.]{#p35378622}
- [Specify the grid interval of the resulting raster map.]{#p35378623}
- [Specify the units of linear measurement of the output map grid
  size.]{#p35378624}
- [Specify the northernmost coordinate of the file to be
  imported.]{#p35378625}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35378626}
- [Define the output map.]{#p35378627}
- [Specify the southernmost coordinate of the file to be
  imported.]{#p35378628}
- [Specify whether all polygons have unique identifiers.]{#p35378629}
- [Specify whether the primary key values be used as map zone
  values.]{#p35378630}
- [Specify the westernmost coordinate of the file to be
  imported.]{#p35378631}

## Methods {#p35378632 .heading2 fragmentid="58763"}

- [[GetCoordinatesRange](getcoordinatesrange_kg_translatorlibs_mfbnaobject_m.htm "GetCoordinatesRange Method (MFBNA - Keigan Grid)"){#h386123
  .jumptemplate target="_self"}]{#p35378633}
- [[ImportMap](importmap_kg_translatorlibs_mfbnaobject_m.htm "ImportMap Method (MFBNA - Keigan Grid)"){#h386124
  .jumptemplate target="_self"}]{#p35378634}

The methods of the MFBNA object provide the following controls and
information:

- [Return the coordinates defining the extent of the input
  map.]{#p35378636}
- [Translate a file in Boundary file (.bna) format, rasterizing the data
  and producing a file in .mfm format.]{#p35378637}

## Remarks {#p35378638 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
