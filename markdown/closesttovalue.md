##### ClosestToValue Property (MFLegend - Keigan Grid) {#t381315 .heading5}

The ClosestToValue property defines the data value in a specific map
that is closest (using the decision rule specified by the *Criteris*
parameter) to the value defined by the
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object named by the *Cell* parameter.

## Syntax {#p35213410 .heading2 fragmentid="5002"}

`object.ClosestToValue(Cell,Criteria)`{.monospace}

## Elements {#p35213412 .heading2 fragmentid="321635"}

*object*

Required. The
[MFLegend](mflegend.htm "MFLegend Object (Keigan Grid)"){#h383689
.jumptemplate target="_self"} object.

*Cell*

Required. The
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953_2
.jumptemplate target="_self"} object defining the value used as a
\"target.\"

*Criteria*

Required. The
[MFClosestCellCriteria](mfclosestcellcriteria.htm "MFClosestCellCriteria Enumeration (Keigan Grid)"){#h384060
.jumptemplate target="_self"} value defining the decision rule for
finding the closest value within the map.

## DataType {#p35213419 .heading2 fragmentid="417352"}

[MFLegendEntry](mflegendentry.htm "MFLegendEntry Object (Keigan Grid)"){#h383692
.jumptemplate target="_self"}.

## Remarks {#p35213421 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
