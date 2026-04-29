### MFGeometry Object (Keigan Grid) {#t381204 .heading3}

The MFGeometry object builds a map geometry that assigns real world
coordinates (either Latitude/Longitude or UTMmeters) to each cell in the
map. The new coordinates can be made available for other functions, such
as distance calculations, display, or output.

The user must assign a name to the map geometry, specify the coordinate
units of the reference points used to build the geometry, choose the
complexity of the set of equations used to build the geometry, and enter
the reference points. The reference points are defined by row/column
coordinates and corresponding real-world coordinate, either
Latitude/Longitude or UTM meters.

## Properties {#p35200336 .heading2 fragmentid="900"}

- [[Built](built.htm "Built Property (MFGeometry - Keigan Grid)"){#h383884
  .jumptemplate target="_self"}]{#p35200337}
- [[Complexity](complexity.htm "Complexity Property (MFGeometry - Keigan Grid)"){#h383740
  .jumptemplate target="_self"}]{#p35200338}
- [[Flipped](flipped.htm "Flipped Property (MFGeometry - Keigan Grid)"){#h383885
  .jumptemplate target="_self"}]{#p35200339}
- [[GeometryHandle](geometryhandle.htm "GeometryHandle Property (MFGeometry - Keigan Grid)"){#h383886
  .jumptemplate target="_self"}]{#p35200340}
- [[GeometryUnits](geometryunits.htm "GeometryUnits Property (MFGeometry - Keigan Grid)"){#h383724
  .jumptemplate target="_self"}]{#p35200341}
- [[Item](item_kg_mfenginelib_mfgeometryobject_p.htm "Item Property (MFGeometry - Keigan Grid)"){#h383887
  .jumptemplate target="_self"}]{#p35200342}
- [[Name](name_kg_mfenginelib_mfgeometryobject_p.htm "Name Property (MFGeometry - Keigan Grid)"){#h383888
  .jumptemplate target="_self"}]{#p35200343}
- [[PointCount](pointcount_kg_mfenginelib_mfgeometryobject_p.htm "PointCount Property (MFGeometry - Keigan Grid)"){#h383889
  .jumptemplate target="_self"}]{#p35200344}

The properties of the MFGeometry object provide the following
information and controls:

- [Indicate whether or not the new map geometry was successfully
  built]{#p35200346}
- [Specify the equation set used to calculate the new map
  geometry]{#p35200347}
- [Indicate when the map geometry is rotated more than 45 degrees from
  the row-column coordinate system]{#p35200348}
- [Specify the units of the user-input reference points]{#p35200349}
- [Define the name of the new map geometry]{#p35200350}
- [Indicate the number of reference points input]{#p35200351}

## Methods {#p35200352 .heading2 fragmentid="58763"}

- [[AddPoint](addpoint.htm "AddPoint Method (MFGeometry - Keigan Grid)"){#h383890
  .jumptemplate target="_self"}]{#p35200353}
- [[Build](build.htm "Build Method (MFGeometry - Keigan Grid)"){#h383891
  .jumptemplate target="_self"}]{#p35200354}
- [[Copy](copy_kg_mfenginelib_mfgeometryobject_m.htm "Copy Method (MFGeometry - Keigan Grid)"){#h383892
  .jumptemplate target="_self"}]{#p35200355}
- [[Equals](equals.htm "Equals Method (MFGeometry - Keigan Grid)"){#h383893
  .jumptemplate target="_self"}]{#p35200356}
- [[RCtoXY](rctoxy.htm "RCToXY Method (MFGeometry - Keigan Grid)"){#h383894
  .jumptemplate target="_self"}]{#p35200357}
- [[RemovePoint](removepoint.htm "RemovePoint Method (MFGeometry - Keigan Grid)"){#h383895
  .jumptemplate target="_self"}]{#p35200358}
- [[XYToRC](xytorc.htm "XYToRC Method (MFGeometry - Keigan Grid)"){#h383896
  .jumptemplate target="_self"}]{#p35200359}

The methods of the MFGeometry object provide the following controls and
information:

- [Add reference points to the collection used to build the map
  geometry]{#p35200361}
- [Remove reference points from the collection used to build the map
  geometry]{#p35200362}
- [Build the new geometry]{#p35200363}
- [Copy a map geometry]{#p35200364}
- [Set a flag indicating whether two map geometries are
  equal]{#p35200365}
- [Given (row, column) coordinates, return corresponding (x,y)
  coordinates according to the geometry]{#p35200366}
- [Given (x,y) coordinates, return corresponding (row, column)
  coordinates according to the geometry]{#p35200367}

## Remarks {#p35200368 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
