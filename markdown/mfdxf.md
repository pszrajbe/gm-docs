### MFDxf Object (Keigan Grid) {#t382702 .heading3}

The MFDxf object is used to import and rasterize files in Drawing
eXchange Format (.dxf) created by AutoCad or other drafting, drawing, or
mapping packages. The DXF files are in ASCII text format and can be
opened and examined using any text editor. The files must have the
extension \".dxf.\"

The
[Contents](contents_kg_translatorlibs_mfdxfobject_p.htm "Contents Property (MFDxf - Keigan Grid)"){#h386156
.jumptemplate target="_self"} property, specifying how data values are
assigned to the output map, the
[GridSize](gridsize_kg_translatorlibs_mfdxfobject_p.htm "GridSize Property (MFDxf - Keigan Grid)"){#h386157
.jumptemplate target="_self"} property, defining the grid interval of
the resulting raster map, the
[FileName](filename_kg_translatorlibs_mfdxfobject_p.htm "FileName Property (MFDxf - Keigan Grid)"){#h386158
.jumptemplate target="_self"} property, naming the input file, and the
[East](east_kg_translatorlibs_mfdxfobject_p.htm "East Property (MFDxf - Keigan Grid)"){#h386159
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfdxfobject_p.htm "North Property (MFDxf - Keigan Grid)"){#h386160
.jumptemplate target="_self"},
[South](south_kg_translatorlibs_mfdxfobject_p.htm "South Property (MFDxf - Keigan Grid)"){#h386161
.jumptemplate target="_self"}, and
[West](west_kg_translatorlibs_mfdxfobject_p.htm "West Property (MFDxf - Keigan Grid)"){#h386162
.jumptemplate target="_self"} properties, defining the extent of the map
to be imported, must all be defined. The
[East](east_kg_translatorlibs_mfdxfobject_p.htm "East Property (MFDxf - Keigan Grid)"){#h386159_2
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfdxfobject_p.htm "North Property (MFDxf - Keigan Grid)"){#h386160_2
.jumptemplate target="_self"},
[South](south_kg_translatorlibs_mfdxfobject_p.htm "South Property (MFDxf - Keigan Grid)"){#h386161_2
.jumptemplate target="_self"}, and
[West](west_kg_translatorlibs_mfdxfobject_p.htm "West Property (MFDxf - Keigan Grid)"){#h386162_2
.jumptemplate target="_self"} properties can be Latitude/Longitude
values, UTM meters, or X/Y coordinates, depending on the coordinate
system used by the input map.

The
[AllLayers](alllayers.htm "AllLayers Property (MFDxf - Keigan Grid)"){#h386163
.jumptemplate target="_self"} and
[Layer](layer_kg_translatorlibs_mfdxfobject_p.htm "Layer Property (MFDxf - Keigan Grid)"){#h386164
.jumptemplate target="_self"} properties are used in conjunction,
defining whether the data from all layers, or only from one, specified,
layer are used to create the output map. The
[IgnoreLastPointofPolylines](ignorelastpointofpolylines.htm "IgnoreLastPointofPolylines Property (MFDxf - Keigan Grid)"){#h385470
.jumptemplate target="_self"} properties must be defined when the input
file erroneously repeats the first point of polyline objects at the end
of the point list.

## Properties {#p35384509 .heading2 fragmentid="900"}

- [[AllLayers](alllayers.htm "AllLayers Property (MFDxf - Keigan Grid)"){#h386163_2
  .jumptemplate target="_self"}]{#p35384510}
- [[Contents](contents_kg_translatorlibs_mfdxfobject_p.htm "Contents Property (MFDxf - Keigan Grid)"){#h386156_2
  .jumptemplate target="_self"}]{#p35384511}
- [[CoordinateSystem](coordinatesystem_kg_translatorlibs_mfdxfobject_p.htm "CoordinateSystem Property (MFDxf - Keigan Grid)"){#h386165
  .jumptemplate target="_self"}]{#p35384512}
- [[East](east_kg_translatorlibs_mfdxfobject_p.htm "East Property (MFDxf - Keigan Grid)"){#h386159_3
  .jumptemplate target="_self"}]{#p35384513}
- [[FileName](filename_kg_translatorlibs_mfdxfobject_p.htm "FileName Property (MFDxf - Keigan Grid)"){#h386158_2
  .jumptemplate target="_self"}]{#p35384514}
- [[Graphics](graphics_kg_translatorlibs_mfdxfobject_p.htm "Graphics Property (MFDxf - Keigan Grid)"){#h386166
  .jumptemplate target="_self"}]{#p35384515}
- [[GridSize](gridsize_kg_translatorlibs_mfdxfobject_p.htm "GridSize Property (MFDxf - Keigan Grid)"){#h386157_2
  .jumptemplate target="_self"}]{#p35384516}
- [[IgnoreLastPointofPolylines](ignorelastpointofpolylines.htm "IgnoreLastPointofPolylines Property (MFDxf - Keigan Grid)"){#h385470_2
  .jumptemplate target="_self"}]{#p35384517}
- [[Layer](layer_kg_translatorlibs_mfdxfobject_p.htm "Layer Property (MFDxf - Keigan Grid)"){#h386164_2
  .jumptemplate target="_self"}]{#p35384518}
- [[North](north_kg_translatorlibs_mfdxfobject_p.htm "North Property (MFDxf - Keigan Grid)"){#h386160_3
  .jumptemplate target="_self"}]{#p35384519}
- [ProgressIndicator]{#p35384520}
- [[ResultMap](resultmap_kg_translatorlibs_mfdxfobject_p.htm "ResultMap Property (MFDxf - Keigan Grid)"){#h386168
  .jumptemplate target="_self"}]{#p35384521}
- [[South](south_kg_translatorlibs_mfdxfobject_p.htm "South Property (MFDxf - Keigan Grid)"){#h386161_3
  .jumptemplate target="_self"}]{#p35384522}
- [[West](west_kg_translatorlibs_mfdxfobject_p.htm "West Property (MFDxf - Keigan Grid)"){#h386162_3
  .jumptemplate target="_self"}]{#p35384523}

The properties of the MFDxf object provide the following information and
controls:

- [Specify whether all layers of the input (.dxf) file will be
  rasterized as a single map layer, or only a single, specified
  layer.]{#p35384525}
- [Specify whether the data values of the output file will be assigned
  as elevation or z-values, or as uniquely assigned values.]{#p35384526}
- [Define the coordinate geometry associated with the imported
  file.]{#p35384527}
- [Specify the easternmost coordinate of the file to be
  imported.]{#p35384528}
- [Give the file name of the file to be imported or of the file
  resulting from exporting an .*mfm* file.]{#p35384529}
- [Graphics]{#p35384530}
- [Specify the grid interval of the resulting raster map.]{#p35384531}
- [Specify whether the last point of polyline objects is to be
  ignored.]{#p35384532}
- [Specify which layer of the input (.*dxf)* file to import when the
  AllLayers property is \"False.\"]{#p35384533}
- [Specify the northernmost coordinate of the file to be
  imported.]{#p35384534}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35384535}
- [Define the output map.]{#p35384536}
- [Specify the southernmost coordinate of the file to be
  imported.]{#p35384537}
- [Specify the westernmost coordinate of the file to be
  imported.]{#p35384538}

## Methods {#p35384539 .heading2 fragmentid="58763"}

- [[ExportGraphics](exportgraphics_kg_translatorlibs_mfdxfobject_m.htm "ExportGraphics Method (MFDxf - Keigan Grid)"){#h386169
  .jumptemplate target="_self"}]{#p35384540}
- [[GetCoordinatesRange](getcoordinatesrange_kg_translatorlibs_mfdxfobject_m.htm "GetCoordinatesRange Method (MFDxf - Keigan Grid)"){#h386170
  .jumptemplate target="_self"}]{#p35384541}
- [[ImportGraphics](importgraphics_kg_translatorlibs_mfdxfobject_m.htm "ImportGraphics Method (MFDxf - Keigan Grid)"){#h386171
  .jumptemplate target="_self"}]{#p35384542}
- [[ImportMap](importmap_kg_translatorlibs_mfdxfobject_m.htm "ImportMap Method (MFDxf - Keigan Grid)"){#h386172
  .jumptemplate target="_self"}]{#p35384543}

The methods of the MFDxf object provide the following controls and
information:

- [Translate a collection of vector graphic objects to .*dxf*
  format.]{#p35384545}
- [Return the coordinates defining the extent of the input
  map.]{#p35384546}
- [Translate a file in Drawing exchange Format (.*dxf*), producing a
  collection of vector raster objects.]{#p35384547}
- [Translate a file in Drawing exchange Format (.*dxf*), rasterizing the
  data and producing a file in *.mfm* format.]{#p35384548}

## Remarks {#p35384549 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
