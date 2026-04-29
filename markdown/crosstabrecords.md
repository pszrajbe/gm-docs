##### CrossTabRecords Property (MFScoreReport - Keigan Grid) {#t382447 .heading5}

The CrossTabRecords property defines an ADO record set resulting from
the Score Report operation. There is one record for each combination of
region and data value. Each record contains six values:

- [The map zone value in the zone map for the particular
  region;]{#p35531114}
- [The data value;]{#p35531115}
- [The number of cells occuring in that region that have the data value
  ;]{#p35531116}
- [The percentage of data cells (non-[![](arrowright.gif){#i388396
  .expandicon
  border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
  .expandingblocktemplate target="_self"} cells) in the data map having
  the particular data value;]{#p35531117}

  ::: {#d388396 .expandingblock style="display:none"}
  Void is a special map data value indicating the absence of data.
  :::
- [The percentage of data cells (non-Void cells) in the region having
  the particular data value;]{#p35531118}
- [The percentage of data cells having the particular value that fall
  into the region;]{#p35531119}
- [The \"percent overlap,\" which is computed as the average of (1) the
  percentage of data cells in the region having the specific value
  and (2) the percentage of cells in the region that coincide with data
  map cells having the specified value.]{#p35531120}

## Syntax {#p35531121 .heading2 fragmentid="5002"}

`object.CrossTabRecords`{.monospace}

## Elements {#p35531123 .heading2 fragmentid="321635"}

*object*

Required. The
[MFScoreReport](mfscorereport.htm "MFScoreReport Object (Keigan Grid)"){#h384945
.jumptemplate target="_self"} object.

## DataType {#p35531126 .heading2 fragmentid="417352"}

## Remarks {#p35531127 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
