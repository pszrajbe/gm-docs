##### ApplyGrayscaleColorSequence Method (Layer - GeoMedia Grid) {#t380616 .heading5}

The ApplyGrayscaleColorSequence method generates a grayscale color
sequence and applies it to an MFMap object. Note: By default, GeoMedia
Grid Map Operations assign a transparent color to all cells in a result
layer. The grayscaled color ramp starts at black and ends with white.
This color ramp is applied sequentially (i.e. colors are assigned to
legend entries at equally-spaced intervals along the color path).

## Syntax {#p35431877 .heading2 fragmentid="5002"}

`object.ApplyGrayscaleColorSequence(rasterLayer)`{.monospace}

## Elements {#p35431879 .heading2 fragmentid="321635"}

`o`{.monospace}*bject*

Required. The
[Layer](LayerObject.htm "Layer Object (GeoMedia Grid)"){#h386503
.jumptemplate target="_self"} object.

*rasterLayer*

The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object that defines which raster layer is
to be colored using the grayscaled color sequence.

## Return Type {#p35431884 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p35431886 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
