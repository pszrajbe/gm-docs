##### AllLayers Property (MFDxf - Keigan Grid) {#t382711 .heading5}

Files in Drawing eXchange Format can consist of more than one layer.
When the AllLayers property is \"True,\" all layers of the input (.dxf)
file are rasterized and used to create the output (.mfm) file. Objects
in different layers of the input file may be superimposed; when this is
the case, the values of the objects \"on top\" will be used to create
the rasterized objects of the result file.

## Syntax {#p35384606 .heading2 fragmentid="5002"}

`object.AllLayers`{.monospace}

## Elements {#p35384608 .heading2 fragmentid="321635"}

*object*

Required. The [MFDxf](mfdxf.htm "MFDxf Object (Keigan Grid)"){#h385987
.jumptemplate target="_self"} object.

## DataType {#p35384611 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35384613 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
