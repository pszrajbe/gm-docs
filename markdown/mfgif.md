### MFGif Object (Keigan Grid) {#t382758 .heading3}

The MFGif object is used to import and export files in GIF format
(Graphic Interchange Format). The GIF images have a color depth of 8
bits and a palette of 256 colors. When maps having more than 256 colors
are exported to GIF format, color fidelity is sacrificed. Files for
import have a \".gif\" extension. When a GIF file is imported to .mfm
format, zone values are assigned to each of up to 256 colors, with
values ranging from 0 to 255.

To translate a file from .gif to .mfm format using the
[ImportMap](importmap_kg_translatorlibs_mfgifobject_m.htm "ImportMap Method (MFGif - Keigan Grid)"){#h386243
.jumptemplate target="_self"} method, the
[FileName](filename_kg_translatorlibs_mfgifobject_p.htm "FileName Property (MFGif - Keigan Grid)"){#h386244
.jumptemplate target="_self"} property must be defined.

To translate a file from .*mfm* to .gif format using the
[ExportMap](exportmap_kg_translatorlibs_mfgifobject_m.htm "ExportMap Method (MFGif - Keigan Grid)"){#h386245
.jumptemplate target="_self"} method, the
[SourceMap](sourcemap_kg_translatorlibs_mfgifobject_p.htm "SourceMap Property (MFGif - Keigan Grid)"){#h386246
.jumptemplate target="_self"} property must be defined.

## Properties {#p35394404 .heading2 fragmentid="900"}

- [[FileName](filename_kg_translatorlibs_mfgifobject_p.htm "FileName Property (MFGif - Keigan Grid)"){#h386244_2
  .jumptemplate target="_self"}]{#p35394405}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfgifobject_p.htm "ProgressIndicator Property (MFGif - Keigan Grid)"){#h386247
  .jumptemplate target="_self"}]{#p35394406}
- [[ResultMap](resultmap_kg_translatorlibs_mfgifobject_p.htm "ResultMap Property (MFGif - Keigan Grid)"){#h386248
  .jumptemplate target="_self"}]{#p35394407}
- [[SourceMap](sourcemap_kg_translatorlibs_mfgifobject_p.htm "SourceMap Property (MFGif - Keigan Grid)"){#h386246_2
  .jumptemplate target="_self"}]{#p35394408}

The properties of the MFGif object provide the following information and
controls:

- [Give the file name of the file to be imported, or the file resulting
  from exporting a .*mfm* file.]{#p35394410}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35394411}
- [Define the imported map.]{#p35394412}
- [Specify the map to export.]{#p35394413}

## Methods {#p35394414 .heading2 fragmentid="58763"}

- [[ExportMap](exportmap_kg_translatorlibs_mfgifobject_m.htm "ExportMap Method (MFGif - Keigan Grid)"){#h386245_2
  .jumptemplate target="_self"}]{#p35394415}
- [[ImportMap](importmap_kg_translatorlibs_mfgifobject_m.htm "ImportMap Method (MFGif - Keigan Grid)"){#h386243_2
  .jumptemplate target="_self"}]{#p35394416}

The methods of the MFGif object provide the following controls and
information:

- [Translate a file in .mfm format, producing a file in GIF
  format.]{#p35394418}
- [Translate a file in GIF format, producing a file in .*mfm*
  format.]{#p35394419}

## Remarks {#p35394420 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
