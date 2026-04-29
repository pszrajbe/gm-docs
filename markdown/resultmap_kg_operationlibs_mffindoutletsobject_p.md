##### ResultMap Property (MFFindOutlets - Keigan Grid) {#t382086 .heading5}

The ResultMap property defines the output map of the FindOutlets
operation The result map is based on the map of elevation values defined
by the
[ElevationMap](elevationmap_kg_operationlibs_mffindoutletsobject_p.htm "ElevationMap Property (MFFindOutlets - Keigan Grid)"){#h385217
.jumptemplate target="_self"} property, with those cells within each
watershed having elevation values less than the outlet value being
reassigned the value of the outlet. for that watershed.

## Syntax {#p35304515 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35304517 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFindOutlets](mffindoutlets.htm "MFFindOutlets Object (Keigan Grid)"){#h385223
.jumptemplate target="_self"} object.

## DataType {#p35304520 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35304522 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
