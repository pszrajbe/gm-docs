##### VerticalExaggeration Property (MF3DMapView - Keigan Grid) {#t381010 .heading5}

The VerticalExaggeration property specifies a value between -1000 and
1000 that determines the vertical exaggeration of the surface layer in
the three-dimensional view. A VerticalExaggeration value of 1000
produces a view with vertical values 10 times the input; 0 produces a
scene with no vertical exaggeration; -100 produces a flat scene, with no
relief; and -1000 produces a scene in which the relief has been
reversed, and vertical values are -10 times the input.

## Syntax {#p35135223 .heading2 fragmentid="5002"}

`object.VerticalExaggeration`{.monospace}

## Elements {#p35135225 .heading2 fragmentid="321635"}

*object*

Required. The
[MF3DMapView](mf3dmapview.htm "MF3DMapView Object (Keigan Grid)"){#h383519
.jumptemplate target="_self"} object.

## DataType {#p35135228 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35135230 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
