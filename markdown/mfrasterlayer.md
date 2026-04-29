### MFRasterLayer Object (Keigan Grid) {#t381822 .heading3}

The MFRasterLayer object defines a raster map that is displayed with the
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} control.

More than one raster map can be displayed in an
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640_2
.jumptemplate target="_self"} control, but only one can be active at a
given time. The cells making up a raster map can be either visible or
invisible. Map layers have a stacking order. This order, plus the
visibility/non-visiblity of the various cells making up the layers,
determines which zones of which raster maps can be seen.

An MFRasterLayer object is created using the Add method of the
[MFRasterLayers](mfrasterlayers.htm "MFRasterLayers Object (Keigan Grid)"){#h384670
.jumptemplate target="_self"} object.

## Properties {#p35259002 .heading2 fragmentid="900"}

- [[DirectionArrows](directionarrows.htm "DirectionArrows Property (MFRasterLayer - Keigan Grid)"){#h384803
  .jumptemplate target="_self"}]{#p35259003}
- [[DrawColor](drawcolor.htm "DrawColor Property (MFRasterLayer - Keigan Grid)"){#h384804
  .jumptemplate target="_self"}]{#p35259004}
- [[DrawMode](drawmode_kg_mfmapviewlib_mfrasterlayerobject_p.htm "DrawMode Property (MFRasterLayer - Keigan Grid)"){#h384673
  .jumptemplate target="_self"}]{#p35259005}
- [[DrawValue](drawvalue.htm "DrawValue Property (MFRasterLayer - Keigan Grid)"){#h384805
  .jumptemplate target="_self"}]{#p35259006}
- [[Locked](locked_kg_mfmapviewlib_mfrasterlayerobject_p.htm "Locked Property (MFRasterLayer - Keigan Grid)"){#h384806
  .jumptemplate target="_self"}]{#p35259007}
- [[Magnifier](magnifier.htm "Magnifier Property (MFRasterLayer - Keigan Grid)"){#h384807
  .jumptemplate target="_self"}]{#p35259008}
- [[Map](map_kg_mfmapviewlib_mfrasterlayerobject_p.htm "Map Property (MFRasterLayer - Keigan Grid)"){#h384808
  .jumptemplate target="_self"}]{#p35259009}
- [[Name](name_kg_mfmapviewlib_mfrasterlayerobject_p.htm "Name Property (MFRasterLayer - Keigan Grid)"){#h384809
  .jumptemplate target="_self"}]{#p35259010}
- [[Opacity](opacity_property_mfrasterlayer_keigan_grid.htm "Opacity Property (MFRasterLayer - Keigan Grid)"){#h384810
  .jumptemplate target="_self"}]{#p35259011}
- [[UndoList](undolist.htm "UndoList Property (MFRasterLayer - Keigan Grid)"){#h384811
  .jumptemplate target="_self"}]{#p35259012}
- [[Visible](visible_kg_mfmapviewlib_mfrasterlayerobject_p.htm "Visible Property (MFRasterLayer - Keigan Grid)"){#h384812
  .jumptemplate target="_self"}]{#p35259013}
- [[XOffset](xoffset_kg_mfmapviewlib_mfrasterlayerobject_p.htm "XOffset Property (MFRasterLayer - Keigan Grid)"){#h384813
  .jumptemplate target="_self"}]{#p35259014}
- [[YOffset](yoffset_kg_mfmapviewlib_mfrasterlayerobject_p.htm "YOffset Property (MFRasterLayer - Keigan Grid)"){#h384814
  .jumptemplate target="_self"}]{#p35259015}

The properties of the MFRasterLayer object provide the following
information and controls:

- [A flag indicating whether flow direction arrows are
  visible.]{#p35259017}
- [Define the color used by a raster drawing tool as an
  [MFColor](mfcolor.htm "MFColor Object (Keigan Grid)"){#h383675
  .jumptemplate target="_self"}.]{#p35259018}
- [A mathematical definition of how the colors of the raster maps
  displayed in the control combine to produce the final visual
  effect.]{#p35259019}
- [Define the value assigned to a raster drawing tool.]{#p35259020}
- [A flag indicating whether the layer is locked, that is, not available
  for editing.]{#p35259021}
- [A flag indicating whether the numeric magnifying glass tool (if
  active) displays information from the layer.]{#p35259022}
- [The MFMap object referred to by the layer.]{#p35259023}
- [The user-specified name of the layer.]{#p35259024}
- [A list of map commands that can be undone and redone.]{#p35259025}
- [A flag indicating whether the layer is visible or
  invisible.]{#p35259026}
- [The horizontal and vertical distance of the upper left corner of the
  layer from the upper left corner of the control.]{#p35259027}

## Methods {#p35259028 .heading2 fragmentid="58763"}

There are no methods associated with the MFRasterLayer object.

## Remarks {#p35259030 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
