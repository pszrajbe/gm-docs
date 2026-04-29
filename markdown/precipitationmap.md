##### PrecipitationMap Property (MFDrain - Keigan Grid) {#t382018 .heading5}

The PrecipitationMap property specifies a map of precipitation values.
Precipitation values must be nonnegative, and there must be at least one
non-zero value in the map. The cell resolution of the map must be the
same as that of the map identified by the
[SurfaceMap](surfacemap_kg_operationlibs_mfdrainobject_p.htm "SurfaceMap Property (MFDrain - Keigan Grid)"){#h385128
.jumptemplate target="_self"} property. The data units of the output map
will be the same as those specified for the precipitation map (if any).

The PrecipitationMap property must be defined when the
[PrecipitationIsMap](precipitationismap.htm "PrecipitationIsMap Property (MFDrain - Keigan Grid)"){#h385127
.jumptemplate target="_self"} property is \"True.\"

## Syntax {#p35300694 .heading2 fragmentid="5002"}

`object.PrecipitationMap`{.monospace}

## Elements {#p35300696 .heading2 fragmentid="321635"}

*object*

Required. The
[MFDrain](mfdrain.htm "MFDrain Object (Keigan Grid)"){#h384916
.jumptemplate target="_self"} object.

## DataType {#p35300699 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35300701 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
