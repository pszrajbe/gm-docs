### MFBitmap Object (Keigan Grid) {#t382658 .heading3}

The MFBitmap object is used to import and export files in Window Bitmap
format. The bitmap images can be grayscale (1, 2, 4, or 8 bits deep),
paletted color images (1, 2, 4, or 8 bits deep), or full color (24 bits
deep). Files for import must be uncompressed and have a .*bmp*
extension. When a bitmap file is imported to .*mfm* format, the legend
text of the resulting file will reflect the map zone colors, being
either the palette or grayscale index number or the numerical value of
the 16-bit color.

To translate a file from .*bmp* to .*mfm* format using the
[ImportMap](importmap_kg_translatorlibs_mfbitmapobject_m.htm "ImportMap Method (MFBitmap - Keigan Grid)"){#h386096
.jumptemplate target="_self"} method, the
[FileName](filename_kg_translatorlibs_mfbitmapobject_p.htm "FileName Property (MFBitmap - Keigan Grid)"){#h386097
.jumptemplate target="_self"} property must be defined.

To translate a file from .*mfm* to .*bmp* format using the
[ExportMap](exportmap_kg_translatorlibs_mfbitmapobject_m.htm "ExportMap Method (MFBitmap - Keigan Grid)"){#h386098
.jumptemplate target="_self"} method, the
[BitsPerDatum](bitsperdatum.htm "BitsPerDatum Property (MFBitmap - Keigan Grid)"){#h386099
.jumptemplate target="_self"} and
[SourceMap](sourcemap_kg_translatorlibs_mfbitmapobject_p.htm "SourceMap Property (MFBitmap - Keigan Grid)"){#h386100
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35377827 .heading2 fragmentid="900"}

- [[BitsPerDatum](bitsperdatum.htm "BitsPerDatum Property (MFBitmap - Keigan Grid)"){#h386099_2
  .jumptemplate target="_self"}]{#p35377828}
- [[FileName](filename_kg_translatorlibs_mfbitmapobject_p.htm "FileName Property (MFBitmap - Keigan Grid)"){#h386097_2
  .jumptemplate target="_self"}]{#p35377829}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfbitmapobject_p.htm "ProgressIndicator Property (MFBitmap - Keigan Grid)"){#h386101
  .jumptemplate target="_self"}]{#p35377830}
- [[ResultMap](resultmap_kg_translatorlibs_mfbitmapobject_p.htm "ResultMap Property (MFBitmap - Keigan Grid)"){#h386102
  .jumptemplate target="_self"}]{#p35377831}
- [[SourceMap](sourcemap_kg_translatorlibs_mfbitmapobject_p.htm "SourceMap Property (MFBitmap - Keigan Grid)"){#h386100_2
  .jumptemplate target="_self"}]{#p35377832}

The properties of the MFBitmap object provide the following information
and controls:

- [Specify the number of bytes per datum.]{#p35377834}
- [Give the file name of the file to be imported, or the file resulting
  from exporting a .*mfm* file.]{#p35377835}
- [Indicate the computational progress of the operation and allow
  cancelation.]{#p35377836}
- [Define the output map.]{#p35377837}
- [Specify the input map.]{#p35377838}

## Methods {#p35377839 .heading2 fragmentid="58763"}

- [[ExportMap](exportmap_kg_translatorlibs_mfbitmapobject_m.htm "ExportMap Method (MFBitmap - Keigan Grid)"){#h386098_2
  .jumptemplate target="_self"}]{#p35377840}
- [[ImportMap](importmap_kg_translatorlibs_mfbitmapobject_m.htm "ImportMap Method (MFBitmap - Keigan Grid)"){#h386096_2
  .jumptemplate target="_self"}]{#p35377841}

The methods of the MFBitmap object provide the following controls and
information:

- [Translate a file in *.mfm* format, producing a file in Windows Bitmap
  format.]{#p35377843}
- [Translate a file in Windows Bitmap format, producing a file in .*mfm*
  format.]{#p35377844}

## Remarks {#p35377845 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
