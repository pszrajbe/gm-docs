#### MFMapCommand Enumeration (Keigan Grid) {#t381745 .heading4}

The
[DoCommand](docommand_kg_mfmapviewlib_mfmapviewcontrol_m.htm "DoCommand Method (MFMapView - Keigan Grid)"){#h384677
.jumptemplate target="_self"} method of the
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} object takes a CommandID parameter of type
MFMapCommand.

*mfGraphicCopyCommand*

Copy the selected graphic object(s).

*mfGraphicCutCommand*

Cut the selected graphic object(s).

*mfGraphicFillStyleCommand*

Apply graphic object fill style choices to selected graphic object(s).

*mfGraphicLineStyleCommand*

Apply graphic line style choices to selected graphic object(s).

*mfGraphicMoveBackCommand*

Move the selected graphic object(s) back in the stacking order.

*mfGraphicMoveForwardCommand*

Move the selected graphic object(s) forward in the stacking order.

*mfGraphicMoveToBackCommand*

Make the selected graphic object(s) the backmost.

*mfGraphicMoveToFrontCommand*

Make the selected graphic object(s) the frontmost.

*mfGraphicPasteCommand*

Paste the contents of the clipboard.

*mfGraphicPropertiesCommand*

Display the properties of the selected graphic object(s).

*mfGraphicReshapeCommand*

Reshape the selected graphic object(s).

*mfGraphicTextStyleCommand*

Apply text object style choices to selected graphic text object(s).

*mfRasterClearcommand*

Change the value of all selected cells to [![](arrowright.gif){#i388396
.expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}, and change the appropriate
legend entries to reflect the change.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfRasterCopyCommand*

Copy to the clipboard all the cell and legend entry properties of the
selected cells.

*mfRasterCutCommand*

Copy to the clipboard all the cell and legend entry properties of the
selected cells, and change the value of all selected cells to
[![](arrowright.gif){#i388396_2 .expandicon
border="0"}Void](javascript:toggleBlock('388396_2') "Void"){#h388396_2
.expandingblocktemplate target="_self"}. and change the appropriate
legend entries to reflect the change.

::: {#d388396_2 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfRasterPasteCommand*

Paste to the active raster map all the cell and legend entry properties
copied to the clipboard, aligning the upper left corner of the pasted
cells with the upper left corner of the selection marquee.

*mfRaterSelectAllCommand*

Select all cells in the active raster map.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
