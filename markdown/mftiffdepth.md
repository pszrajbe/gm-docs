##### MFTiffDepth Enumeration (Keigan Grid) {#t382874 .heading5}

The
[Depth](depth_kg_translatorlibs_mftiffobject_p.htm "Depth Property (MFTiff - Keigan Grid)"){#h386413
.jumptemplate target="_self"} property of the
[MFTiff](mftiff.htm "MFTiff Object (Keigan Grid)"){#h385996
.jumptemplate target="_self"} object is of type MFTiffDepth. The
enumeration defines the color depth of the TIFF file resulting from
exporting an .mfm file.

*mfZoneColors24bits*

Exports the map as a full 24-bit color image.

*mfZoneColors8bitsPalette*

Exports the map as an 8-bit indexed paletted image.

*mfZoneValues16bitsColors*

Exports the values of the map as if they were 16-bit color values, 0
high-bit and three groups of 5-bit color information for the red, green,
and blue channels. This option is useful for composite images generated
from separate remote sensing bands. The color information is expanded to
24-bits before being written to the file as there is no 16-bit storage
option in TIFF file specifications.

*mfZoneValues8bitsGrayscale*

Exports the values of the map as if they were 8-bit grayscale
information with 0 = black and 255 = white. This option is useful for
separating the bands of a composite image for use in remote sensing data
processing applications. All values will be condensed to the range 0 to
255 by performing a MOD 256 on the values.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
