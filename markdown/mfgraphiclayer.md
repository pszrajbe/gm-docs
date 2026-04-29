### MFGraphicLayer Object (Keigan Grid) {#t381750 .heading3}

The MFGraphicLayer object defines a map graphic layer containing one or
more graphic objects. The graphic objects within a layer have a stacking
order, with \"1\" indicating the topmost object.

More than one graphic layer can be associated with a map, and while only
one layer can be active at a time, more than one layer can be visible.
Map layers have a stacking order; this order, plus the
visibility/non-visiblity of the layers determines which graphic objects
can be seen.

A MFGraphicLayer object is created using the
[Add](add_kg_mfmapviewlib_mfgraphiclayersobject_m.htm "Add Method (MFGraphicLayers - Keigan Grid)"){#h384685
.jumptemplate target="_self"} method of the
[MFGraphicLayers](mfgraphiclayers.htm "MFGraphicLayers Object (Keigan Grid)"){#h384668
.jumptemplate target="_self"} object.

## Properties {#p35252665 .heading2 fragmentid="900"}

- [[ContextFlags](contextflags_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "ContextFlags Property (MFGraphicLayer)"){#h384675
  .jumptemplate target="_self"}]{#p35252666}
- [[Count](count_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "Count Property (MFGraphicLayer - Keigan Grid)"){#h384686
  .jumptemplate target="_self"}]{#p35252667}
- [[FillStyle](fillstyle_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "FillStyle Property (MFGraphicLayer - Keigan Grid)"){#h384687
  .jumptemplate target="_self"}]{#p35252668}
- [[Item](item_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "Item Property (MFGraphicLayer - Keigan Grid)"){#h384688
  .jumptemplate target="_self"}]{#p35252669}
- [[LineStyle](linestyle_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "LineStyle Property (MFGraphicLayer - Keigan Grid)"){#h384689
  .jumptemplate target="_self"}]{#p35252670}
- [[Locked](locked_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "Locked Property (MFGraphicLayer - Keigan Grid)"){#h384690
  .jumptemplate target="_self"}]{#p35252671}
- [[Name](name_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "Name Property (MFGraphicLayer - Keigan Grid)"){#h384691
  .jumptemplate target="_self"}]{#p35252672}
- [[Visible](visible_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "Visible Property (MFGraphicLayer - Keigan Grid)"){#h384692
  .jumptemplate target="_self"}]{#p35252673}
- [[XOffset](xoffset_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "XOffset Property (MFRasterLayer - Keigan Grid)"){#h384693
  .jumptemplate target="_self"}]{#p35252674}
- [[YOffset](yoffset_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "YOffset Property (MFGraphicLayer - Keigan Grid)"){#h384694
  .jumptemplate target="_self"}]{#p35252675}

The properties of the MFGraphicLayer object provide the following
information and controls:

- [Specify context menu items that appear in response to a Right Click
  event.]{#p35252677}
- [A count of the total number of graphic objects in the
  layer.]{#p35252678}
- [Define the default fill style.]{#p35252679}
- [A pointer to individual graphic objects in the layer.]{#p35252680}
- [Define the default line style.]{#p35252681}
- [A flag indicating whether the layer is locked, that is, not available
  for editing.]{#p35252682}
- [The name of the layer.]{#p35252683}
- [A flag indicating whether the layer is visible or
  invisible.]{#p35252684}
- [Define the horizontal and vertical distance between the upper left
  corner of the current graphic layer and the upper left corner of the
  control.]{#p35252685}

## Methods {#p35252686 .heading2 fragmentid="58763"}

- [[Activate](activate.htm "Activate Method (MFGraphicLayer - Keigan Grid)"){#h384695
  .jumptemplate target="_self"}]{#p35252687}
- [[Add](add_kg_mfmapviewlib_mfgraphiclayerobject_m.htm "Add Method (MFGraphicLayer - Keigan Grid)"){#h384696
  .jumptemplate target="_self"}]{#p35252688}
- [[DeleteSelected](deleteselected.htm "DeleteSelected Method (MFGraphicLayer - Keigan Grid)"){#h384697
  .jumptemplate target="_self"}]{#p35252689}
- [[FindByID](findbyid.htm "FindByID Method (MFGraphicLayer - Keigan Grid)"){#h384698
  .jumptemplate target="_self"}]{#p35252690}
- [[FindByRef](findbyref.htm "FindByRef Method (MFGraphicLayer - Keigan Grid)"){#h384699
  .jumptemplate target="_self"}]{#p35252691}
- [[Get](get.htm "Get Method (MFGraphicLayer - Keigan Grid)"){#h384700
  .jumptemplate target="_self"}]{#p35252692}
- [[GetSelected](getselected.htm "GetSelected Method (MFGraphicLayer - Keigan Grid)"){#h384701
  .jumptemplate target="_self"}]{#p35252693}

1.  [[Move](move_kg_mfmapviewlib_mfgraphiclayerobject_m.htm "Move Method (MFGraphicLayer - Keigan Grid)"){#h384702
    .jumptemplate target="_self"}]{#p35252694}
2.  [[Put](put.htm "Put Method (MFGraphicLayer - Keigan Grid)"){#h384703
    .jumptemplate target="_self"}]{#p35252695}
3.  [[Remove](remove_kg_mfmapviewlib_mfgraphiclayerobject_m.htm "Remove Method (MFGraphicLayer - Keigan Grid)"){#h384704
    .jumptemplate target="_self"}]{#p35252696}
4.  [[Replace](replace.htm "Replace Method (MFGraphicLayer - Keigan Grid)"){#h384705
    .jumptemplate target="_self"}]{#p35252697}
5.  [[Select](select.htm "Select Method (MFGraphicLayer - Keigan Grid)"){#h384706
    .jumptemplate target="_self"}]{#p35252698}

The methods of the MFGraphicLayer object can be used to:

1.  [Make a graphic layer active.]{#p35252700}
2.  [Add a graphic object to the layer.]{#p35252701}
3.  [Delete the selected graphic object or objects from the
    layer.]{#p35252702}
4.  [Return the current index of the graphic object having a specified
    ID.]{#p35252703}
5.  [Return the current index of the graphic object having a specified
    object reference.]{#p35252704}
6.  [Get a list of graphic objects.]{#p35252705}
7.  [Get the selected object or objects from the layer.]{#p35252706}
8.  [Move the graphic object up or down in the layer stacking
    order.]{#p35252707}
9.  [Put the graphic objects of a specified list into the graphic
    layer.]{#p35252708}
10. [Remove a specified graphic object or objects from the
    layer.]{#p35252709}
11. [Replace a specified graphic object with a different or altered
    object.]{#p35252710}
12. [Select one or more graphic objects in the layer.]{#p35252711}

## Remarks {#p35252712 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
