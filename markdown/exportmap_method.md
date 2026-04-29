##### ExportMap Method (ZIRFL - Grid Analysis) {#t382914 .heading5}

The ExportMap method exports the MFMap in the SourceMap property to
storage in the format specified in the GGImageFormat argument and the
standard specified in the GGImageStandard argument.

## Syntax {#p35429908 .heading2 fragmentid="5002"}

*object.ExportMap(GGImageStandard, GGImageFormat)*

## Elements {#p35429910 .heading2 fragmentid="321635"}

*object*

Required. The
[ZIRFL](zirfl_object.htm "ZIRFL Object (Grid Analysis)"){#h386478
.jumptemplate target="_self"} object.

*GGImageStandard*

Supported values (image standards for GGImageStandard are:

ggTIFF

*GGImageFormat*

Supported values (image formats) for GGImageFormat are:

- [Uncompressed32BitData]{#p35429918}
- [Uncompressed8BitGrayscale]{#p35429919}
- [Compressed24BitColor]{#p35429920}
- [Uncompressed24BitColor]{#p35429921}
- [Compressed8BitGrayscale]{#p35429922}

The Uncompressed32BitData option is auto sensing.  The output format
type will match the map value type, i.e. fixed or float.

The Grayscale options encode the result of the average of the red,
green, and blue color bands.

## Return Type {#p35429925 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p35429927 .heading2 fragmentid="146480"}

The ExportMap method requires that the
[SourceMap](sourcemap_property.htm "SourceMap Property (ZIRFL - Grid Analysis)"){#h386472
.jumptemplate target="_self"} and
[FileName](filename_property_gg_translatorlibs_zirflobject.htm "FileName Property (ZIRFL - Grid Analysis)"){#h386471
.jumptemplate target="_self"} properties be populated. If these
properties are not populated or are improperly populated, an exception
is thrown detailing the missing information.  If the file specified by
the FileName property exists, that file will be overwritten by this
method.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
