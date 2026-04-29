#### MFCellDrawModeType Enumeration (Keigan Grid) {#t381743 .heading4}

The
[DrawMode](drawmode_kg_mfmapviewlib_mfrasterlayerobject_p.htm "DrawMode Property (MFRasterLayer - Keigan Grid)"){#h384673
.jumptemplate target="_self"} property of the
[MFRasterLayer](mfrasterlayer.htm "MFRasterLayer Object (Keigan Grid)"){#h384669
.jumptemplate target="_self"} object is of type MFCellDrawMode. When
more than one raster map is viewed using the MFMapView control the
visual appearance of the maps is determined by map stacking order and
the way in which the colors of the different maps interact. The
MFCellDrawMode enumeration specifies the visual color interactions of
the stacked raster maps, depending on the relative position of the maps
in the stacking order.

The visual results are determined by combining the Red, Green, and Blue
components of the colors on a cell-by-cell basis.

*mfAddOverColor*

For a given cell, the result color is produced by summing the Red
components of each map, the Green components of each map, and Blue
components of each map. If a sum exceeds 255, it is \"rolled over.\"
That is, the value of the sum, modulo 255, is used.

*mfAddPinColor*

For a given cell, the result color is produced by summing the Red
components of each map, the Green components of each map, and Blue
components of each map. If a sum exceeds 255, the value 255 is used for
that component of the result color.

*mfBlendColor*

For a given cell, the result color is produced by averaging the Red
components of each map, the Green components of each map, and Blue
components of each map.

*mfBurnColor*

This blend mode is the inverse of the Screen mode.

*mfColorColor*

The blended view color is composed of the hue and saturation of the
foreground and the lightness of the background.

*mfCoverCell*

For a given cell, the result color is the color of the topmost (in the
stack) non-transparent cell.

*mfDifferenceColor*

The blended view color is the absolute value of the difference of the
foreground and background colors.

*mfDivideColor*

The blended view color is the quotient of the foreground and background
colors, or, if the result is greater than 255, then 255 (white) is used.

*mfDodgeColor*

This blend mode is the inverse of the Multiply mode.

*mfHueColor*

The blended view color is composed of the hue of the foreground and the
saturation and value of the background.

*mfMaxColor*

For a given cell, the result color is produced by using the maximum Red
component value, the maximum Green component value, and maximum Blue
component value of all the maps in the stack.

*mfMinColor*

For a given cell, the result color is produced by using the minimum Red
component value, the minimum Green component value, and minimum Blue
component value of all the maps in the stack.

*mfMultiplyColor*

The blended view color is the product of the foreground and background
colors, divided by 255.

*mfOverlayColor*

This blend mode is a combination of Multiply and Screen.

*mfSaturationColor*

The blended view color is composed of the saturation of foreground and
the hue and value of the background.

*mfScreenColor*

The blend mode is similar to Multiply, except both the input colors and
the result are inverted.

*mfSubOverColor*

For a given cell, the result color is produced by subtracting the Red
components of each map, the Green components of each map, and Blue
components of each map. If a difference is less than zero, it is
\"rolled over.\" That is, the value of the difference, modulo 255, is
used.

*mfSubPinColor*

For a given cell, the result color is produced by subtracting the Red
components of each map, the Green components of each map, and Blue
components of each map. If a difference is less than zero, the value 0
is used for that component of the result color.

*mfValueColor*

The blended view color is composed of the value of foreground and the
saturation and hue of the background.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
