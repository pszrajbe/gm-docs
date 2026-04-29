#### MFShape Object (Keigan Grid) {#t382815 .heading4}

The MFShape object is used to import spatial and attribute data saved in
ARC/INFO® or ArcView® Shapefile format, and to export graphic layers to
Shape format.

Shapefiles have three parts: a file of geographic objects with the
extension .shp, a dBASE table file containing attribute information
associated with the geographic objects, and having the extension .dbf;
and an index file linking the geographic shapes with the dBASE table and
having the extension .shx. The .shp file contains both the geogrpahic
objects and a coordinate system. The attribute file contains one or more
types of attribute data associated with the geographic objects. For
example, the spatial data file might contain the boundaries of electoral
districts and the attribute file might contain demographic data,
including population, income levels, and education.

The Import method results in a raster .mfm file containing rasterized
geographic objects. The map zone values act as indexes to the database
table of geographic attributes.

The ImportGraphics method results in a map layer of graphic objects. The
graphic object indexes act as indexes to the database table of
geographic attributes.

The ExportGraphics method results in Shapefile having the extents and
geographic objects defined by the
[Graphics](graphics_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "Graphics Property (MFShape - Keigan Grid)"){#h386325
.jumptemplate target="_self"} property, the coodinate system defined by
the
[ExportGeometry](exportgeometry.htm "ExportGeometry Property (MFShape - Keigan Grid)"){#h386326
.jumptemplate target="_self"} property, the attribute data defined by
the
[DBRecords](dbrecords_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "DBRecords Property (MFShape - Keigan Grid)"){#h386327
.jumptemplate target="_self"} property, and the file name specified by
the
[ExportFileName](exportfilename.htm "ExportFileName Property (MFShape - Keigan Grid)"){#h386328
.jumptemplate target="_self"} property.

## Properties {#p35396839 .heading2 fragmentid="900"}

- [[DBRecords](dbrecords_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "DBRecords Property (MFShape - Keigan Grid)"){#h386327_2
  .jumptemplate target="_self"}]{#p35396840}
- [[East](east_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "East Property (MFShape - Keigan Grid)"){#h386329
  .jumptemplate target="_self"}]{#p35396841}
- [[ExportFileName](exportfilename.htm "ExportFileName Property (MFShape - Keigan Grid)"){#h386328_2
  .jumptemplate target="_self"}]{#p35396842}
- [[ExportGeometry](exportgeometry.htm "ExportGeometry Property (MFShape - Keigan Grid)"){#h386326_2
  .jumptemplate target="_self"}]{#p35396843}
- [[FileName](filename_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "FileName Property (MFShape - Keigan Grid)"){#h386330
  .jumptemplate target="_self"}]{#p35396844}
- [[Graphics](graphics_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "Graphics Property (MFShape - Keigan Grid)"){#h386325_2
  .jumptemplate target="_self"}]{#p35396845}
- [[GridSize](gridsize_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "GridSize Property (MFShape - Keigan Grid)"){#h386331
  .jumptemplate target="_self"}]{#p35396846}
- [[North](north_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "North Property (MFShape - Keigan Grid)"){#h386332
  .jumptemplate target="_self"}]{#p35396847}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "ProgressIndicator Property (MFShape - Keigan Grid)"){#h386333
  .jumptemplate target="_self"}]{#p35396848}
- [[ResultMap](resultmap_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "ResultMap Property (MFShape - Keigan Grid)"){#h386334
  .jumptemplate target="_self"}]{#p35396849}
- [[South](south_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "South Property (MFShape - Keigan Grid)"){#h386335
  .jumptemplate target="_self"}]{#p35396850}
- [[West](west_kg_translatorlibs_mfshapelibrary_mfshapeobject_p.htm "West Property (MFShape - Keigan Grid)"){#h386336
  .jumptemplate target="_self"}]{#p35396851}

The properties of the MFShape object provide the following information
and controls:

- [Define a database table of geographic attributes associated with the
  imported map.]{#p35396853}
- [Specify the eastern extent of the file to be imported.]{#p35396854}
- [Define the file name of the .shp file resulting from the export
  process.]{#p35396855}
- [Define the coordinate space geometry used to create the .shp file
  resulting from the export process.]{#p35396856}
- [Give the file name of the file to be imported.]{#p35396857}
- [Define the graphic layer to be exported to Shape format.]{#p35396858}
- [Specify the grid interval of an imported raster map.]{#p35396859}
- [Specify the northern extent of the file to be imported.]{#p35396860}
- [Indicate the computational progress of the import process and allow
  cancellation.]{#p35396861}
- [Define the resulting graphic layer.]{#p35396862}
- [Define the resulting raster layer.]{#p35396863}
- [Specify the southern extent of the file to be imported.]{#p35396864}
- [Specify the western extent of the file to be imported.]{#p35396865}

## Methods {#p35396866 .heading2 fragmentid="58763"}

- [[ExportGraphics](exportgraphics_kg_translatorlibs_mfshapelibrary_mfshapeobject_m.htm "ExportGraphics Method (MFShape - Keigan Grid)"){#h386337
  .jumptemplate target="_self"}]{#p35396867}
- [[Import](import_kg_translatorlibs_mfshapelibrary_mfshapeobject_m.htm "Import Method (MFShape - Keigan Grid)"){#h386338
  .jumptemplate target="_self"}]{#p35396868}
- [[ImportGraphics](importgraphics_kg_translatorlibs_mfshapelibrary_mfshapeobject_m.htm "ImportGraphics Method (MFShape - Keigan Grid)"){#h386339
  .jumptemplate target="_self"}]{#p35396869}

The methods of the MFShape object provide the following controls and
information:

- [Produce a Shapefile (geographic and attribute data) from a graphic
  layer, map geometry, and database table of geographic attribute
  data.]{#p35396871}
- [Produce a raster map layer having data content, extent and coordinate
  system defined by the properties of the MFShape object, and a database
  table of geographic attribute data.]{#p35396872}
- [Produce a graphic map layer having data content, extent and
  coordinate system defined by the properties of the MFShape object, and
  a database table of geographic attribute data.]{#p35396873}

## Remarks {#p35396874 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
