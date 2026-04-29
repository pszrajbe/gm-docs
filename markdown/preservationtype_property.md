##### PreservationType Property (MFWarp2 - Keigan Grid) {#t382584 .heading5}

The PreservationType property sets or returns how color or data will be
handled during the interpolation process.

## Syntax {#p35369660 .heading2 fragmentid="5002"}

`object.PreservationType`{.monospace}

## Elements {#p35369662 .heading2 fragmentid="321635"}

*object*

Required. The
[MFWarp2](mfwarp2.htm "MFWarp2 Object (Keigan Grid)"){#h384940
.jumptemplate target="_self"} object.

## DataType {#p35369665 .heading2 fragmentid="417352"}

MFPreservationTypes, read-write

## Remarks {#p35369667 .heading2 fragmentid="146480"}

The possible values for PreservationTypes are as follows:

- [mfData]{#p35369669}

  When the mfData option is selected, all color values will be discarded
  and the result will be a black-to-gray color sequence from the lowest
  value to the highest value in the layer.  Data values will be
  determined by the Interpolation Method selected.

- [mfColor]{#p35369671}

  When the mfColor option is selected, all data values in the source map
  will be discarded and will be replaced with an RGB color value.  The
  RGB value will be determined by the Interpolation Method selected.  A
  given raster legend entry will also have the same color value as the
  zone data value.  This option is useful when reprojecting raster
  layers such as aerial photography or other imagery.  It is not
  recommended to use this option on spatial data, as data values will be
  lost.

- [mfDataWithColorInterpolatedFromSourceMap]{#p35369673}

  When the mfDataWithColorInterpolatedFromSourceMap option is selected,
  neither color nor data values will be discarded.  Data will take
  precedence over color.  If a cell at the top-left has a value of 1 and
  is assigned a color of red, and a cell at the lower-right is assigned
  a value of 1 and a color of green, since the top-left cell shares the
  same value, it will also be assigned a color of green.

- [mfDataWithColorSequencedFromSourceMap]{#p35369675}

  When the mfDataWithColorSequencedFromSourceMap is selected, data
  values will be preserved and all colors in the result will be
  sequenced with the original color sequence assigned to the source
  layer.  This provides the best possible color interpolation for
  continuous data layers.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
