##### LineSkip Property (MFBinary - Keigan Grid) {#t382648 .heading5}

When a binary file is in BIL (Band Interleaved by Line) format, all
spectral bands of an image are integrated and stored in one file. The
first line of the first band is followed by the first line of the second
band, then the first line of the third band, and so on, up to the number
of bands. The subsequent lines are interleaved in the same fashion. To
import the image corresponding to a specific band out of a total of n
bands, the first line of that band must be located and then the next
(n-1) lines skipped in order to get the second line, then again to get
the third, and so forth.

The LineSkip property should be set equal to the number of spectral
bands minus one. The first line of the band is located by setting the
[HeaderSize](headersize.htm "HeaderSize Property (MFBinary - Keigan Grid)"){#h386060
.jumptemplate target="_self"} property equal to the total number of
bytes (header and other bands) that precede that first line at the
beginning of the file.

## Syntax {#p35376143 .heading2 fragmentid="5002"}

`object.LineSkip`{.monospace}

## Elements {#p35376145 .heading2 fragmentid="321635"}

*object*

Required. The
[MFBinary](mfbinary.htm "MFBinary Object (Keigan Grid)"){#h385982
.jumptemplate target="_self"} object.

## DataType {#p35376148 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35376150 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
