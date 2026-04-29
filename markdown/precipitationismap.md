##### PrecipitationIsMap Property (MFDrain - Keigan Grid) {#t382017 .heading5}

When the PrecipitationIsMap property is \"True,\" precipitation values
are defined by the
[PrecipitationMap](precipitationmap.htm "PrecipitationMap Property (MFDrain - Keigan Grid)"){#h385129
.jumptemplate target="_self"} property. When the PrecipitationIsMap
property is \"False,\" a single precipitation value is supplied by the
[PrecipitationValue](precipitationvalue.htm "PrecipitationValue Property (MFDrain - Keigan Grid)"){#h385130
.jumptemplate target="_self"} property. The PrecipitationIsMap property
must be defined, otherwise an error will result.

## Syntax {#p35300675 .heading2 fragmentid="5002"}

`object.PrecipitationIsMap`{.monospace}

## Elements {#p35300677 .heading2 fragmentid="321635"}

*object*

Required. The
[MFDrain](mfdrain.htm "MFDrain Object (Keigan Grid)"){#h384916
.jumptemplate target="_self"} object.

## DataType {#p35300680 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35300682 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
