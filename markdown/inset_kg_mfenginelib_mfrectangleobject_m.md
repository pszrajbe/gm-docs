##### Inset Method (MFRectangle - Keigan Grid) {#t381493 .heading5}

The Inset method shrinks the rectangle by removing from both the left
and right sides the number of columns specified by the *dx* parameter
and by removing from both the top and bottom the number of rows
specified by the *dy* parameter.

![](384304.gif){#f384304 .embeddedgiffiletemplate height="130"
width="170" vspace="0" hspace="0" align="bottom" border="0"}

The parameters *dx* and *dy* can be negative. A negative *dx* parameter
results in columns being added to the rectangle and a negative *dy*
parameter results in rows being added to the rectangle.

An error will be thrown, and no change made to the rectangle, if there
is a raster map associated with the
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object.

## Syntax {#p35520350 .heading2 fragmentid="5002"}

`object.Inset(dx,dy)`{.monospace}

## Elements {#p35520352 .heading2 fragmentid="321635"}

**object**

Required. The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707_2
.jumptemplate target="_self"} object.

**dx**

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value specifying the horizontal
inset.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

**dy**

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} value specifying the vertical
inset.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35520360 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
