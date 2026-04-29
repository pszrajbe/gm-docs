##### Select Method (MFGraphicLayer - Keigan Grid) {#t381763 .heading5}

The Select method places the specified graphic object in the current
selection. The graphic object can either be added to the current
selection (when the *Add* parameter is \"True\") or replace all graphic
objects in the selection (when the *Add* parameter is \"False.\")

## Syntax {#p35253785 .heading2 fragmentid="5002"}

`object.Select(Index,Add)`{.monospace}

## Elements {#p35253787 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGraphicLayer](mfgraphiclayer.htm "MFGraphicLayer Object (Keigan Grid)"){#h384667
.jumptemplate target="_self"} object

*Index*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} pointer to

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*Add*

Required. When this [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} value is \"True,\" the specified
graphic object is added to the current selection. When the value is
\"False,\" the specified graphic object replaces the current selection.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35253794 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
