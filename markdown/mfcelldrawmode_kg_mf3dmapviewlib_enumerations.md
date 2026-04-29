#### MFCellDrawModeType Enumeration (Keigan Grid) {#t380977 .heading4}

When more than one raster map is viewed in the MF3DMapView control, the
visual appearance is affected by the way in which the colors of the
different maps interact. The MFCellDrawMode enumeration specifies the
visual color interactions of the stacked raster maps, depending on the
relative position of the maps in the stacking order. The visual results
are determined by combining the Red, Green, and Blue components of the
colors on a cell-by-cell basis.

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

*mfCoverCell*

For a given cell, the result color is the color of the topmost (in the
stack) non-transparent cell.

*mfMaxColor*

For a given cell, the result color is produced by using the maximum Red
component value, the maximum Green component value, and maximum Blue
component value of all the maps in the stack.

*mfMinColor*

For a given cell, the result color is produced by using the minimum Red
component value, the minimum Green component value, and minimum Blue
component value of all the maps in the stack.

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

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
