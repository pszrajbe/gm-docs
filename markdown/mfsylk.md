### MFSylk Object (Keigan Grid) {#t382846 .heading3}

The MFSylk object is used to import and export files in tabular,
spreadsheet format. SYLK (SYmbolic LinK) files must have fewer than 255
columns, contain only integer values, and must have the file extension
.slk.

To translate a file from .slk to .mfm format using the
[ImportMap](importmap_kg_translatorlibs_mfsylkobject_m.htm "ImportMap Method (MFSylk - Keigan Grid)"){#h386372
.jumptemplate target="_self"} method, the
[FileName](filename_kg_translatorlibs_mfsylkobject_p.htm "FileName Property (MFSylk - Keigan Grid)"){#h386373
.jumptemplate target="_self"} property must be defined.

To translate a file from .mfm to .slk format using the
[ExportMap](exportmap_kg_translatorlibs_mfsylkobject_m.htm "ExportMap Method (MFSylk - Keigan Grid)"){#h386374
.jumptemplate target="_self"} method the
[SourceMap](sourcemap_kg_translatorlibs_mfsylkobject_p.htm "SourceMap Property (MFSylk - Keigan Grid)"){#h386375
.jumptemplate target="_self"} property must be defined.

## Properties {#p35427273 .heading2 fragmentid="900"}

- [[FileName](filename_kg_translatorlibs_mfsylkobject_p.htm "FileName Property (MFSylk - Keigan Grid)"){#h386373_2
  .jumptemplate target="_self"}]{#p35427274}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfsylkobject_p.htm "ProgressIndicator Property (MFSylk - Keigan Grid)"){#h386376
  .jumptemplate target="_self"}]{#p35427275}
- [[ResultMap](resultmap_kg_translatorlibs_mfsylkobject_p.htm "ResultMap Property (MFSylk - Keigan Grid)"){#h386377
  .jumptemplate target="_self"}]{#p35427276}
- [[SourceMap](sourcemap_kg_translatorlibs_mfsylkobject_p.htm "SourceMap Property (MFSylk - Keigan Grid)"){#h386375_2
  .jumptemplate target="_self"}]{#p35427277}

The properties of the MFSylk object provide the following information
and controls:

- [Give the file name of the file to be imported, or the file resulting
  from exporting a .mfm file.]{#p35427279}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35427280}
- [Define the output map.]{#p35427281}
- [Specify the input map.]{#p35427282}

## Methods {#p35427283 .heading2 fragmentid="58763"}

- [[ExportMap](exportmap_kg_translatorlibs_mfsylkobject_m.htm "ExportMap Method (MFSylk - Keigan Grid)"){#h386374_2
  .jumptemplate target="_self"}]{#p35427284}
- [[ImportMap](exportmap_kg_translatorlibs_mfsylkobject_m.htm "ExportMap Method (MFSylk - Keigan Grid)"){#h386374_3
  .jumptemplate target="_self"}]{#p35427285}

The methods of the MFSylk object provide the following controls and
information:

- [Translate a file in .mfm format, producing a file in SYLK
  format.]{#p35427287}
- [Translate a file in SYLK format, producing a file in .mfm
  format.]{#p35427288}

## Remarks {#p35427289 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
