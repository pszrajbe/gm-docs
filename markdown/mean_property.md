##### Mean Property (MFStatistics - Keigan Grid) {#t381530 .heading5}

The Mean property returns the average of all non-void cell values.

## Syntax {#p35241629 .heading2 fragmentid="5002"}

`object.Mean`{.monospace}

## Elements {#p35241631 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStatistics](mfstatistics_object.htm "MFStatistics Object (Keigan Grid)"){#h384180
.jumptemplate target="_self"} object.

## DataType {#p35241634 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}, read-only

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35241636 .heading2 fragmentid="146480"}

Mean is calculated as:

![](384354.gif){#f384354 .embeddedgiffiletemplate height="27"
width="128" vspace="0" hspace="0" align="bottom" border="0"}

Where:

N = Number of non-void zones

x  = Zone value

C = Cell count within the zone

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
