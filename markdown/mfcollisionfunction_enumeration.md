##### MFCollisionFunction Enumeration (GeoMedia Grid) {#t380884 .heading5}

The collision handling function allows custom handling of the
rasterization of point feature classes when more than one point falls
within a cell.

*gmgReplace*

Assigns the last point.  This is the default.

*gmgFirst*

Assigns the first point.

*gmgLast*

Assigns the last point.  Note that this serves the same function as
gmgReplace.

*gmgMaximum*

Assigns the highest value.

*gmgMinimum*

Assigns the lowest value.

*gmgMean*

Assigns the mean (average) of the values.

*gmgMedian*

Assigns the median of the values.

*gmgMode*

Assigns the mode of the values.

*gmgAdd*

Assigns the sum of all values.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
