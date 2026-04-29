##### NewRaster Method (Layer - GeoMedia Grid) {#t380612 .heading5}

The NewRaster method creates a new MFMap object in memory that has the
same extents, internal MFM coordinate system, and cell resolution as the
targetStudyArea.  Note: This method mimics the Grid \> Layer \> New
Layer command in GeoMedia Grid.

## Syntax {#p34450981 .heading2 fragmentid="5002"}

`object.NewRaster(targetStudyArea, valueType, defaultValue)`{.monospace}

## Elements {#p34450983 .heading2 fragmentid="321635"}

*object*

Required. The
[Layer](LayerObject.htm "Layer Object (GeoMedia Grid)"){#h386503
.jumptemplate target="_self"} object.

*targetStudyArea*

The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} object that defines which Study Area to
use as the template for creating the MFMap object. Note: The resulting
MFMap object will have the same extents, coordinate system, and cell
resolution as the targetStudyArea.

*valueType*

The
[MFCellValueType](mfcellvaluetype.htm "MFCellValueType Enumeration (Keigan Grid)"){#h382952
.jumptemplate target="_self"} value that defines the cell value type of
the map.  Data types can either be of type fixed (e.g. Long Integer) or
type float (e.g. Single-precision decimal value).

*defaultValue*

The [MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object that specifies the value used to
populate all of the cells in the resulting MFMap Object. This value must
match the valueType argument. Note: If a null is passed to the function,
all cells in the MFMap object are populated with VOID values.

## Return Type {#p34450992 .heading2 fragmentid="267772"}

*DataType*

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}

*Description*

Contains the new raster layer.

## Remarks {#p34450997 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
