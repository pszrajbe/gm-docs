##### VolumeType Enumeration (Keigan Grid) {#t381925 .heading5}

The
[VolumeType](yolumetype.htm "VolumeType Property (KGIncrementalVolume - Keigan Grid)"){#h385000
.jumptemplate target="_self"} property of the
[KGIncrementalVolume](kfincrementalvolume.htm "KGIncrementalVolume Object (Keigan Grid)"){#h385005
.jumptemplate target="_self"} object is of type VolumeType. The
enumeration specifies whether the user wants all possible volumes or
just those volumes below or above the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999
.jumptemplate target="_self"} cell value or
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998
.jumptemplate target="_self"} property value..

*kgVolume*

The volume of each non-VOID cell in the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_2
.jumptemplate target="_self"} map or the volume of each cell if the
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_2
.jumptemplate target="_self"} property is used. If the value of the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997
.jumptemplate target="_self"} is greater than the value at that cell for
the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_3
.jumptemplate target="_self"} or
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_3
.jumptemplate target="_self"} value, the result value will be positive.
If the value of the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_2
.jumptemplate target="_self"} is less than the value at that cell for
the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_4
.jumptemplate target="_self"} or
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_4
.jumptemplate target="_self"} value, the result value will be negative.

*kgVolumeAbove*

The volume of each non-VOID cell in the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_5
.jumptemplate target="_self"} map or the volume of each cell if the
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_5
.jumptemplate target="_self"} property is used. If the value of the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_3
.jumptemplate target="_self"} is greater than the value at that cell for
the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_6
.jumptemplate target="_self"} or
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_6
.jumptemplate target="_self"} value, the result value will be 0. If the
value of the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_4
.jumptemplate target="_self"} is less than the value at that cell for
the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_7
.jumptemplate target="_self"} or
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_7
.jumptemplate target="_self"} value, the result value will be negative.

*kgVolumeBelow*

The volume of each non-VOID cell in the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_8
.jumptemplate target="_self"} map or the volume of each cell if the
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_8
.jumptemplate target="_self"} property is used. If the value of the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_5
.jumptemplate target="_self"} is greater than the value at that cell for
the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_9
.jumptemplate target="_self"} or
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_9
.jumptemplate target="_self"} value, the result value will be positive.
If the value of the
[SurfaceMap](surfacemap_kg_operationlibs_kgincrementalvolume_p.htm "SurfaceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384997_6
.jumptemplate target="_self"} is less than the value at that cell for
the
[SourceMap](sourcemap_kg_operationlibs_kgincrementalvolume_p.htm "SourceMap Property (KGIncrementalVolume - Keigan Grid)"){#h384999_10
.jumptemplate target="_self"} or
[CartographicPlane](cartographicplane.htm "CartographicPlane Property (KGIncrementalVolume - Keigan Grid)"){#h384998_10
.jumptemplate target="_self"} value, the result value will be 0.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
