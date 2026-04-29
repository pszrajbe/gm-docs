### MFFeature Object (GeoMedia Grid) {#t380859 .heading3}

The MFFeature object provides interoperability between GeoMedia Grid
raster format and GeoMedia.  The MFFeature object is used to import from
GeoMedia GRecordset objects to an MFMap object and to export from the
GeoMedia Grid vector format to a GeoMedia GRecordset object.

## Properties {#p34870905 .heading2 fragmentid="900"}

- [[CellRes](cellres_gg_translatorlibs_mffeatureobject_p.htm "CellRes Property (MFFeature - GeoMedia Grid)"){#h383347
  .jumptemplate target="_self"}]{#p34870906}
- [[CollisionHandlingType](collisionhandlingtype.htm "CollisionHandlingType Property (MFFeature- GeoMedia Grid)"){#h383348
  .jumptemplate target="_self"}]{#p34870907}
- [[ComputationBaseUnit](computationbaseunit.htm "ComputationBaseUnit Property (MFFeature - GeoMedia Grid)"){#h383349
  .jumptemplate target="_self"}]{#p34870908}
- [[CoordinateSystem](coordsystem_gg_translatorlibs_mfarcinfoasciiinfoobject_p.htm "CoordSystem Property (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383304
  .jumptemplate target="_self"}]{#p34870909}
- [[FeatureName](featurename_property.htm "FeatureName Property (MFFeature - GeoMedia Grid)"){#h383350
  .jumptemplate target="_self"}]{#p34870910}
- [[GDBIndex](gdbindex.htm "GDBIndex Property (MFFeature - GeoMedia Grid)"){#h383351
  .jumptemplate target="_self"}]{#p34870911}
- [[GDBRecords](gdbrecords_gg_translatorlibs_mffeatureobject_p.htm "GDBIndex Property (MFFeature - GeoMedia Grid)"){#h383352
  .jumptemplate target="_self"}]{#p34870912}
- [[InputGeometry](inputgeometry_gg_translatorlibs_mffeatureobject_p.htm "InputGeometry Property (MFFeature - GeoMedia Grid)"){#h383353
  .jumptemplate target="_self"}]{#p34870913}
- [[InputGraphicList](inputgraphiclist_property.htm "InputGraphicList Property (MFFeature - GeoMedia Grid)"){#h383354
  .jumptemplate target="_self"}]{#p34870914}
- [[InputSpaceId](inputspaceid_property.htm "InputSpaceId Property (MFFeature - GeoMedia Grid)"){#h383355
  .jumptemplate target="_self"}]{#p34870915}
- [[ProgressIndicator](inputgraphiclist.htm "ProgressIndicator Property (MFFeature - GeoMedia Grid)"){#h383356
  .jumptemplate target="_self"}]{#p34870916}
- [[OutputSpaceId](outputspaceid_property.htm "OutputSpaceId Property (MFFeature - GeoMedia Grid)"){#h383357
  .jumptemplate target="_self"}]{#p34870917}
- [[ResultMap](resultmap_gg_translatorlibs_mffeatureobject_p.htm "ResultMap Property (MFFeature - GeoMedia Grid)"){#h383358
  .jumptemplate target="_self"}]{#p34870918}
- [[ResultMapType](resultmaptype_property.htm "ResultMapType Property (MFFeature - GeoMedia Grid)"){#h383359
  .jumptemplate target="_self"}]{#p34870919}
- [[SourceComputationBaseUnit](sourcecomputationbaseunit_property.htm "SourceComputationBaseUnit Property (MFFeature - GeoMedia Grid)"){#h383360
  .jumptemplate target="_self"}]{#p34870920}
- [[StudyEast](studyeast.htm "StudyEast Property (MFFeature - GeoMedia Grid)"){#h383361
  .jumptemplate target="_self"}]{#p34870921}
- [[StudyNorth](studynorth.htm "StudyNorth Property (MFFeature - GeoMedia Grid)"){#h383362
  .jumptemplate target="_self"}]{#p34870922}
- [[StudySouth](studysouth.htm "StudySouth Property (MFFeature - GeoMedia Grid)"){#h383363
  .jumptemplate target="_self"}]{#p34870923}
- [[StudyWest](studywest.htm "StudyWest Property (MFFeature - GeoMedia Grid)"){#h383364
  .jumptemplate target="_self"}]{#p34870924}

The properties of the MFFeature object provide the following information
and controls:

- [Defines the cell resolution of the raster map created with the
  ImportMap method.]{#p34870926}
- [Allows custom handling of the rasterization of point feature classes
  when more than one point falls within a cell.]{#p34870927}
- [Set the output computation base unit.  This will be the same as the
  target study area computation base unit.]{#p34870928}
- [Defines the geographic projection and coordinate system information
  used to create the raster map produced with the ImportMap
  method.]{#p34870929}
- [Defines the Feature Name to be included for history
  tracking.]{#p34870930}
- [Specifies the field used as the index to the database records
  associated with the feature class used as input for the ImportMap
  method.]{#p34870931}
- [Specifies the record set (i.e., the feature class) to be imported as
  a raster map.]{#p34870932}
- [Defines the geographic projection and coordinate system information
  associated with the graphic layer used as input by the ExportGraphics
  method.]{#p34870933}
- [Defines the GeoMedia Grid vectors to be converted to GRecordset
  format.]{#p34870934}
- [Set the reference space for the input GDBRecords.  This is used when
  transforming points to the coordinate system of the study
  area.]{#p34870935}
- [The ProgressIndicator property provides an interface that shows the
  computational progress of the translation and allows it to be canceled
  prior to completion.]{#p34870936}
- [Sets the reference space for the output study area.]{#p34870937}
- [Defines the raster map resulting from the ImportMap
  method.]{#p34870938}
- [Sets the MFCellValueType of the ResultMap to be either a fixed or
  float format.]{#p34870939}
- [Sets the computation base unit for the source
  GDBRecords.]{#p34870940}
- [Specifies the eastern extent of a rectangle bounding the area to be
  rasterized using the ImportMap method.]{#p34870941}

## Methods {#p34870942 .heading2 fragmentid="58763"}

- [[ExportGraphics](exportgraphics_gg_translatorlibs_mffeatureobject_m.htm "ExportGraphics Method (MFFeature)"){#h383365
  .jumptemplate target="_self"}]{#p34870943}
- [[ImportMap](importmap_gg_translatorlibs_mffeatureobject_m.htm "ImportMap Method (MFFeature - GeoMedia Grid)"){#h383366
  .jumptemplate target="_self"}]{#p34870944}

The methods of the MFFeature object provide the following controls and
information:

- [Uses as input a graphic layer defined by the InputGraphicList
  property, with geographic and coordinate information specified by the
  InputGeometry property, and populates a GeoMedia recordset with that
  information.]{#p34870946}
- [Produces a raster map in .mfm format, having the data content of the
  vector feature classes defined by the GDBIndex and GDBRecords
  properties, and the cell resolution, coordinate system, location, and
  extents, specified by the CellRes, CoodinateSystem,
  ComputationBaseUnit, StudyEast, StudyNorth, StudySouth, and StudyWest
  properties.]{#p34870947}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
