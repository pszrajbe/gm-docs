### MFCells Object (Keigan Grid) {#t381132 .heading3}

The MFCells object defines map properties, including azimuth,
resolution, and map dimensions and coordinate position. Cell data values
and legend entries can be accessed via the properties of this object.

The MFCells object also provides methods to modify a map by drawing
figures of specified size, shape, position, and data value.

## Properties {#p35520491 .heading2 fragmentid="900"}

- [[Azimuth](azimuth_kg_mfenginelib_mfcellsobject_p.htm "Azimuth Property (MFCells - Keigan Grid)"){#h383776
  .jumptemplate target="_self"}]{#p35520492}
- [[Bounds](bounds_kg_mfenginelib_mfcellsobject_p.htm "Bounds Property (MFCells - Keigan Grid)"){#h383777
  .jumptemplate target="_self"}]{#p35520493}
- [[Cell](cell_kg_mfenginelib_mfcellsobject_p.htm "Cell Property (MFCells - Keigan Grid)"){#h383778
  .jumptemplate target="_self"}]{#p35520494}
- [[CellColor](cellcolor_property.htm "CellColor Property (MFCells - Keigan Grid)"){#h383779
  .jumptemplate target="_self"}]{#p35520495}
- [[CellData](celldata_kg_mfenginelib_mfcellsobject_p.htm "CellData Property (MFCells - Keigan Grid)"){#h383780
  .jumptemplate target="_self"}]{#p35520496}
- [[CellIndex](cellindex.htm "CellIndex Property (MFCells - Keigan Grid)"){#h383781
  .jumptemplate target="_self"}]{#p35520497}
- [[CellLegendEntry](celllegendentry.htm "CellLegendEntry Property (MFCells - Keigan Grid)"){#h383782
  .jumptemplate target="_self"}]{#p35520498}
- [[Resolution](resolution.htm "Resolution Property (MFCells - Keigan Grid)"){#h383783
  .jumptemplate target="_self"}]{#p35520499}
- [[Units](units_kg_mfenginelib_mfcellsobject_p.htm "Units Property (MFCells - Keigan Grid)"){#h383784
  .jumptemplate target="_self"}]{#p35520500}

The properties of the MFCells object provide the following information
and controls:

- [Specify the map azimuth.]{#p35520502}
- [Define the map row/column coordinates and position with regard to a
  coordinate system.]{#p35520503}
- [Access the object defining the data value of a specified
  cell.]{#p35520504}
- [Specify the red, green, blue, and alpha color bands for a specific
  cell.]{#p35520505}
- [Access the data value of a specified cell as an MFValue.]{#p35520506}
- [Specify the integer value that uniquely identifies a specific MFCells
  object.]{#p35520507}
- [Access the object defining the legend entry for a specified
  cell.]{#p35520508}
- [Define the cell resolution of the map.]{#p35520509}
- [Specify the units of linear measurement used in the map.]{#p35520510}

## Methods {#p35520511 .heading2 fragmentid="58763"}

- [[DrawLine](drawline.htm "DrawLine Method (MFCells - Keigan Grid)"){#h383785
  .jumptemplate target="_self"}]{#p35520512}
- [[DrawPolyLine](drawpolyline.htm "DrawPolyLine Method (MFCells - Keigan Grid)"){#h383786
  .jumptemplate target="_self"}]{#p35520513}
- [[FillPolygon](fillpolygon.htm "FillPolygon Method (MFCells - Keigan Grid)"){#h383787
  .jumptemplate target="_self"}]{#p35520514}
- [[FillPolygons](fillpolygons.htm "FillPolygons Method (MFCells - Keigan Grid)"){#h383788
  .jumptemplate target="_self"}]{#p35520515}
- [[FloodFill](floodfill.htm "FloodFill Method (MFCells - Keigan Grid)"){#h383789
  .jumptemplate target="_self"}]{#p35520516}
- [[GetColorData](getcolordata.htm "GetColorData Method (MFCells - Keigan Grid)"){#h383790
  .jumptemplate target="_self"}]{#p35520517}
- [[GetIntegerData](getintegerdata.htm "GetIntegerData Method (MFCells - Keigan Grid)"){#h383791
  .jumptemplate target="_self"}]{#p35520518}
- [[GetLineFixed](getlinefixed.htm "GetLineFixed Method (MFCells - Keigan Grid)"){#h383792
  .jumptemplate target="_self"}]{#p35520519}
- [[GetLineFloat](getlinefloat.htm "GetLineFloat Method (MFCells - Keigan Grid)"){#h383793
  .jumptemplate target="_self"}]{#p35520520}
- [[GetLineIsVoid](getlineisvoid.htm "GetLineIsVoid Method (MFCells - Keigan Grid)"){#h383794
  .jumptemplate target="_self"}]{#p35520521}
- [[GetValueData](getvaluedata_kg_mfenginelib_mfcellsobject_m.htm "GetValueData Method (MFCells - Keigan Grid)"){#h383795
  .jumptemplate target="_self"}]{#p35520522}
- [[PutIntegerData](putintegerdata.htm "PutIntegerData Method (MFCells - Keigan Grid)"){#h383796
  .jumptemplate target="_self"}]{#p35520523}
- [[PutLineCell](putlinecell.htm "PutLineCell Method (MFCells - Keigan Grid)"){#h383797
  .jumptemplate target="_self"}]{#p35520524}
- [[PutLineFixed](putlinefixed.htm "PutLineFixed Method (MFCells - Keigan Grid)"){#h383798
  .jumptemplate target="_self"}]{#p35520525}
- [[PutLineFloat](putlinefloat.htm "PutLineFloat Method (MFCells - Keigan Grid)"){#h383799
  .jumptemplate target="_self"}]{#p35520526}
- [[PutValueData](putvaluedata_kg_mfenginelib_mfcellsobject_m.htm "PutValueData Method (MFCells - Keigan Grid)"){#h383800
  .jumptemplate target="_self"}]{#p35520527}

The methods of the MFCells object provide the following controls and
information:

- [Draw a straight line.]{#p35520529}
- [Draw an open or closed empty polygon.]{#p35520530}
- [Draw a filled polygon.]{#p35520531}
- [Draw multiple filled polygons.]{#p35520532}
- [Assign a new value to a set of contiguous, same-value
  cells.]{#p35520533}
- [Get color values for a specified rectangular map area.]{#p35520534}
- [Get integer data values for a specified rectangular map
  area.]{#p35520535}
- [Get an array of integer values that define the location and extent of
  a line.]{#p35520536}
- [Get an array of decimal values that define the location and extent of
  a line.]{#p35520537}
- [Get a Boolean value defining the values of a line as
  [![](arrowright.gif){#i388396 .expandicon
  border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
  .expandingblocktemplate target="_self"} or non-Void.]{#p35520538}

  ::: {#d388396 .expandingblock style="display:none"}
  Void is a special map data value indicating the absence of data.
  :::
- [Get data values from a specified rectangular map area.]{#p35520539}
- [Put integer data values into a specified rectangular map
  area.]{#p35520540}
- [Put data values defined by an array of MFCell objects into a raster
  line.]{#p35520541}
- [Put integer data values into a raster line.]{#p35520542}
- [Put decimal data values into a raster line.]{#p35520543}
- [Put data values into a specified rectangular map area.]{#p35520544}

## Remarks {#p35520545 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
