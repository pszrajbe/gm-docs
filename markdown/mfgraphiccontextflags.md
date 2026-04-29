#### MFGraphicContextFlags Enumeration (Keigan Grid) {#t381744 .heading4}

The
[ContextFlags](contextflags_kg_mfmapviewlib_mfgraphiclayerobject_p.htm "ContextFlags Property (MFGraphicLayer)"){#h384675
.jumptemplate target="_self"} property of the
[MFGraphicLayer](mfgraphiclayer.htm "MFGraphicLayer Object (Keigan Grid)"){#h384667
.jumptemplate target="_self"} object is of type MFGraphicContextFlags.
The enumeration specifies the menu item or items that appear in response
to a right click event when a graphic layer is active.

The value of the enumeration is the sum of the values of the displayed
menu items. When the value of the enumeration is 56 ( 8 + 16 + 32) the
right-click menu displays the items: FillStyle, LineStyle, and
TextStyle. When the value is 127 (1 + 2 + 4 + 8 + 16 + 32 + 64) the
right-click menu displays all the possible the items: Edit, FillStyle,
LineStyle, Properties, Reshape, Shuffle, and TextStyle.

*mfGraphicEditItems*

value = 1

*mfGraphicFillStyleItem*

value = 8

*mfGraphicLineStyleItem*

value = 16

*mfGraphicPropertiesItem*

value = 64

*mfGraphicReshapeItem*

value = 2

*mfGraphicShuffleItems*

value = 4

*mfGraphicTextStyleItem*

value = 32

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
