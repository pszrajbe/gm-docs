##### ImportMap Method (ZIRFL - GeoMedia Grid) {#t382913 .heading5}

The ImportMap method uses the GeoMedia Grid ZIRFL Translator library to
read information from the file specified in the Filename property.
 Extent, rotation, raster type, and Georeferencing information is not
read during this process. This information is read using GeoMedia Grid
ZIRFL Translator Information library.

## Syntax {#p35429891 .heading2 fragmentid="5002"}

*object.ImportMap*

## Elements {#p35429893 .heading2 fragmentid="321635"}

*object*

Required. The
[ZIRFL](zirfl_object.htm "ZIRFL Object (GeoMedia Grid)"){#h386478
.jumptemplate target="_self"} object.

## Return Type {#p35429896 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p35429898 .heading2 fragmentid="146480"}

This method requires that the
[FileName](%22Filename_Property_GG_TranslatorLibs_ZIRFLObject.htm ""Filename_Property_GG_TranslatorLibs_ZIRFLObject.htm"){.jumptemplate
target="_self"} property is populated.  If the FileName property is not
populated, an exception is thrown detailing that the file specified
could not be opened.

Progress messages are raised by means of the
[ProgressIndicator](%22%20ProgressIndicator_Property_GG_TranslatorLibs_ZIRFLObject.htm? "" ProgressIndicator_Property_GG_TranslatorLibs_ZIRFLObject.htm?"){.jumptemplate
target="_self"} callback during this process.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
