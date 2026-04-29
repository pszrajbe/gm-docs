##### MFWarpSampling Enumeration (Keigan Grid) {#t382564 .heading5}

The
[Sampling](sampling_kg_translatorlibs_mfwarpobject_p.htm "Sampling Property (MFWarp - Keigan Grid)"){#h385948
.jumptemplate target="_self"} property of the
[MFWarp](mfwarp.htm "MFWarp Object (Keigan Grid)"){#h384939
.jumptemplate target="_self"} object is of type MFWarpSampling. The
enumeration specifies the method used to distribute data values to the
new, warped geometry of the output map.

*mfBilinear*

The output data value is the weighted average of the data values of the
four closest input map cells (a 2x2 array). Weights are assigned
according to the distance between the output cell center and the input
cell center, with shorter distances resulting in larger weights.

*mfCubic*

The output data value is the weighted average of the data values of the
16 closest input map cells (a 4x4 array). Weights are assigned according
to the distance between the output cell center and the input cell
center, with shorter distances resulting in larger weights.

*mfNearest*

The output data value is equal to the data value of the closest input
cell.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
