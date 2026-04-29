### MFRasterLayers Object (Keigan Grid) {#t381838 .heading3}

The MFRasterLayers object defines a collection of raster map layers
visible in the
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} control. Each raster layer is defined by
an MFMap object. Layers are \"stacked\" with stacking order identified
by the 1-based layer index. While only one layer can be active at a
time, and the active layer must be visible, map zones can be invisible,
allowing zones in \"lower\" raster layers to be seen. Map raster layers
are created and added to the collection by the Add method of the
MFRaster Layers object.

## Properties {#p35259438 .heading2 fragmentid="900"}

- [[Active](active_kg_mfmapviewlib_mfrasterlayersobject_p.htm "Active Property (MFRasterLayers - Keigan Grid)"){#h384831
  .jumptemplate target="_self"}]{#p35259439}
- [[Count](count_kg_mfmapviewlib_mfrasterlayersobject_p.htm "Count Property (MFRasterLayers - Keigan Grid)"){#h384832
  .jumptemplate target="_self"}]{#p35259440}
- [[Item](item_kg_mfmapviewlib_mfrasterlayersobject_p.htm "Item Property (MFRasterLayers - Keigan Grid)"){#h384833
  .jumptemplate target="_self"}]{#p35259441}
- [[SelectionRect](selectionrect.htm "SelectionRect Property (MFRasterLayers - Keigan Grid)"){#h384834
  .jumptemplate target="_self"}]{#p35259442}

The properties of the MFRasterLayers object provide the following
information and controls:

- [Indicate which layer is active.]{#p35259444}
- [A count of the total number of raster layers associated with the map
  view.]{#p35259445}
- [A pointer to individual raster layers in the collection.]{#p35259446}
- [Define a marquee (rectangular, selected map area) when the Selection
  Tool is active.]{#p35259447}

## Methods {#p35259448 .heading2 fragmentid="58763"}

- [[Add](add_kg_mfmapviewlib_mfrasterlayersobject_m.htm "Add Method (MFRasterLayers - Keigan Grid)"){#h384835
  .jumptemplate target="_self"}]{#p35259449}
- [[Move](move_kg_mf3dmapviewlib_mf3drasterlayersobject_m.htm "Move Method (MF3DRasterLayers - Keigan Grid)"){#h383605
  .jumptemplate target="_self"}]{#p35259450}
- [[Remove](remove_kg_mfmapviewlib_mfrasterlayersobject_m.htm "Remove Method (MFRasterLayers - Keigan Grid)"){#h384836
  .jumptemplate target="_self"}]{#p35259451}

The methods of the MFRasterLayers object can be used to:

- [Create a raster layer and add it to the collection.]{#p35259453}
- [Move a raster layer up or down in the stacking order.]{#p35259454}
- [Remove raster layers from the collection.]{#p35259455}

## Remarks {#p35259456 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
