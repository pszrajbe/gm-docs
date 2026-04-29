##### MFSpreadRestriction Enumeration (Keigan Grid) {#t382534 .heading5}

The enumeration specifies the allowable directions of spread
measurement, based on the values of the map defined by the SurfaceMap
property (for both objects.) This is a map of continuous values that
typically represent elevations. When the difference in cell value from
one cell to an adjacent cell is positive, the adjacent cell is
considered \"uphill.\" When the difference in cell value from a cell to
an adjacent cell is negative, the adjacent cell is considered
\"downhill.\"

*mfDownHill*

Only distances that are downhill or on the level will be computed.

*mfNoSpread*

There are no restrictions on the direction in which distances are
computed.

*mfUpHill*

Only distances that are uphill or on the level will be computed.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
