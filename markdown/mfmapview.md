### MFMapView Object (Keigan Grid) {#t381786 .heading3}

The MFMapView object provides the properties, methods, and events that
control the appearance of a collection of graphic and raster layers,
manipulate the displayed data, and receive notification of changes to
the layers.

## Properties {#p35256131 .heading2 fragmentid="900"}

- [[Appearance](appearance_kg_mfmapviewlib_mfmapviewcontrol_p.htm "Appearance Property (MFMapView - Keigan Grid)"){#h384743
  .jumptemplate target="_self"}]{#p35256132}
- [[BorderStyle](borderstyle_kg_mfmapviewlib_mfmapviewcontrol_p.htm "BorderStyle Property (MFMapView - Keigan Grid)"){#h384744
  .jumptemplate target="_self"}]{#p35256133}
- [[Bounds](borderstyle_kg_mfmapviewlib_mfmapviewcontrol_p.htm "BorderStyle Property (MFMapView - Keigan Grid)"){#h384744_2
  .jumptemplate target="_self"}]{#p35256134}
- [[CursorCell](cursorcell.htm "CursorCell Property (MFMapView - Keigan Grid)"){#h384745
  .jumptemplate target="_self"}]{#p35256135}
- [[GraphicLayers](graphiclayers.htm "GraphicLayers Property (MFMapView - Keigan Grid)"){#h384746
  .jumptemplate target="_self"}]{#p35256136}
- [[MapLeft](mapleft.htm "MapLeft Property (MFMapView - Keigan Grid)"){#h384747
  .jumptemplate target="_self"}]{#p35256137}
- [[MapTop](maptop.htm "MapTop Property (MFMapView - Keigan Grid)"){#h384748
  .jumptemplate target="_self"}]{#p35256138}
- [[RasterLayers](rasterlayers_kg_mfmapviewlib_mfmapviewcontrol_p.htm "RasterLayers Property (MFMapView - Keigan Grid)"){#h384749
  .jumptemplate target="_self"}]{#p35256139}
- [[RulerMap](rulermap.htm "RulerMap Property (MFMapView - Keigan Grid)"){#h384750
  .jumptemplate target="_self"}]{#p35256140}
- [[RulerType](rulertype.htm "RulerType Property (MFMapView - Keigan Grid)"){#h384679
  .jumptemplate target="_self"}]{#p35256141}
- [[ScrollBars](scrollbars.htm "ScrollBars Property (MFMapView - Keigan Grid)"){#h384751
  .jumptemplate target="_self"}]{#p35256142}
- [[Tool](tool_kg_mfmapviewlib_mfmapviewcontrol_p.htm "Tool Property (MFMapView - Keigan Grid)"){#h384681
  .jumptemplate target="_self"}]{#p35256143}
- [[Zoom](zoom.htm "Zoom Property (MFMapView - Keigan Grid)"){#h384683
  .jumptemplate target="_self"}]{#p35256144}

The properties of the MFMapView object provide the information and
controls to:

- [Define the form appearance as flat or three-dimensional.]{#p35256146}
- [Define the appearance of the border of the form.]{#p35256147}
- [Define the extent of the displayable area of the control]{#p35256148}
- [Return the row and column coordinates of the cell the cursor
  references.]{#p35256149}
- [Define the collection of graphic layer objects viewed in the
  control.]{#p35256150}
- [Set and return the coordinates of the left and top sides of the
  control relative to the form containing it.]{#p35256151}
- [Define the collection of raster map objects viewed in the
  control.]{#p35256152}
- [Sets and returns the row address of the topmost row of cells visible
  in the control.]{#p35256153}
- [Sets and returns the map used to supply cell-based
  information.]{#p35256154}
- [Sets and returns the ruler type of the active raster map in the
  control.]{#p35256155}
- [Sets and returns the flag that indicates if the scroll bars are
  visible.]{#p35256156}
- [Sets and returns the active map tool.]{#p35256157}
- [Sets and returns the zoom level of the map data displayed in the
  control.]{#p35256158}

## Methods {#p35256159 .heading2 fragmentid="58763"}

- [[AboutBox](aboutbox_kg_mfmapviewlib_mfmapviewcontrol_m.htm "AboutBox Method (MFMapView - Keigan Grid)"){#h384752
  .jumptemplate target="_self"}]{#p35256160}
- [[DoClick](doclick_kg_mfmapviewlib_mfmapviewcontrol_m.htm "DoClick Method (MFMapView - Keigan Grid)"){#h384753
  .jumptemplate target="_self"}]{#p35256161}
- [[DoCommand](docommand_kg_mfmapviewlib_mfmapviewcontrol_m.htm "DoCommand Method (MFMapView - Keigan Grid)"){#h384677
  .jumptemplate target="_self"}]{#p35256162}
- [[GetCoordinate](getcoordinate.htm "GetCoordinate Method (MFMapView - Keigan Grid)"){#h384754
  .jumptemplate target="_self"}]{#p35256163}
- [[Idle](idle.htm "Idle Method (MFMapView - Keigan Grid)"){#h384755
  .jumptemplate target="_self"}]{#p35256164}
- [[Refresh](refresh_kg_mfmapviewlib_mfmapviewcontrol_m.htm "Refresh Method (MFMapView - Keigan Grid)"){#h384756
  .jumptemplate target="_self"}]{#p35256165}
- [[ShowSelection](showselection.htm "ShowSelection Method (MFMapView - Keigan Grid)"){#h384757
  .jumptemplate target="_self"}]{#p35256166}
- [[ZoomIn](zoomin.htm "ZoomIn Method (MFMapView - Keigan Grid)"){#h384758
  .jumptemplate target="_self"}]{#p35256167}
- [[ZoomOut](zoomout.htm "ZoomOut Method (MFMapView - Keigan Grid)"){#h384759
  .jumptemplate target="_self"}]{#p35256168}

The methods of the MFMapView object provide the information and controls
to:

- [Display a dialog box showing the name, version number and copyright
  information for the control.]{#p35256170}
- [Send a mouse click to the control.]{#p35256171}
- [Send a command to the control.]{#p35256172}
- [Calculate the cell row/column coordinates from the screen
  coordinates.]{#p35256173}
- [Maintain animation-type elements.]{#p35256174}
- [Cause the map area to be invalidated, erased, and
  redrawn.]{#p35256175}
- [Change the display of the control so that selected object(s) or
  cell(s) are visible.]{#p35256176}
- [Zoom into the map by one level.]{#p35256177}
- [Zoom out of the map by one level.]{#p35256178}

## Events {#p35256179 .heading2 fragmentid="299612"}

- [[MapChanged](mapchanged_kg_mfmapviewlib_mfmapviewcontrol_e.htm "MapChanged Event (MFMapView - Keigan Grid)"){#h384760
  .jumptemplate target="_self"}]{#p35256180}
- [[MouseDown](mousedown_kg_mfmapviewlib_mfmapviewcontrol_e.htm "MouseDown Event (MFMapView - Keigan Grid)"){#h384761
  .jumptemplate target="_self"}]{#p35256181}
- [[MouseUp](mouseup_kg_mfmapviewlib_mfmapviewcontrol_e.htm "MouseUp Event (MFMapView - Keigan Grid)"){#h384762
  .jumptemplate target="_self"}]{#p35256182}
- [[ObjectAdded](objectadded.htm "ObjectAdded Event (MFMapView - Keigan Grid)"){#h384763
  .jumptemplate target="_self"}]{#p35256183}
- [[ObjectChanged](objectchanged.htm "ObjectChanged Event (MFMapView - Keigan Grid)"){#h384764
  .jumptemplate target="_self"}]{#p35256184}
- [[ObjectDeleted](objectdeleted.htm "ObjectDeleted Event (MFMapView - Keigan Grid)"){#h384765
  .jumptemplate target="_self"}]{#p35256185}
- [[OriginChanged](originchanged_kg_mfmapviewlib_mfmapviewcontrol_e.htm "OriginChanged Event (MFMapView - Keigan Grid)"){#h384766
  .jumptemplate target="_self"}]{#p35256186}
- [[SelectionChanged](selectionchanged.htm "SelectionChanged Event (MFMapView - Keigan Grid)"){#h384767
  .jumptemplate target="_self"}]{#p35256187}

## Remarks {#p35256188 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
