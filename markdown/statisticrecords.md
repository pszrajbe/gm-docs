##### StatisticRecord Property (MFScoreReport - Keigan Grid) {#t382451 .heading5}

The StatisticRecord property defines an ADO record set resulting from
the Score Report operation. Each record contains four values for each
region for which statistics are computed:

- [The map zone value in the zone map for the particular
  region;]{#p35531130}
- [The number of non-[![](arrowright.gif){#i388396 .expandicon
  border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
  .expandingblocktemplate target="_self"} cells (data cells) in the data
  map that fall in the region;]{#p35531131}

  ::: {#d388396 .expandingblock style="display:none"}
  Void is a special map data value indicating the absence of data.
  :::
- [The percentage of the total number of non-Void cell (data cells) that
  fall in the region;]{#p35531132}
- [The specified statistic for that region.]{#p35531133}

## Syntax {#p35531134 .heading2 fragmentid="5002"}

`object.StatisticRecord`{.monospace}

## Elements {#p35531136 .heading2 fragmentid="321635"}

*object*

Required. The
[MFScoreReport](mfscorereport.htm "MFScoreReport Object (Keigan Grid)"){#h384945
.jumptemplate target="_self"} object.

## DataType {#p35531139 .heading2 fragmentid="417352"}

## Remarks {#p35531140 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
