##### FileName Property (ZIRFL - Grid Analysis) {#t382916 .heading5}

The FileName property is used to specify the location (i.e. path) and
filename for the file that is used during either an import map or export
map process.

## Syntax {#p35430682 .heading2 fragmentid="5002"}

*object*.**FileName**

## Elements {#p35430684 .heading2 fragmentid="321635"}

*object*

Required. The
[ZIRFL](zirfl_object.htm "ZIRFL Object (Grid Analysis)"){#h386478
.jumptemplate target="_self"} object.

## DataType {#p35430687 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"}, read-write

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p35430689 .heading2 fragmentid="146480"}

The FileName property is mandatory.

If the translator is being used to import data, the FileName property is
used as the import source (i.e. where the data is read from).

If the translator is being used to export data, the FileName property is
used as the export target (i.e., where the data is written to).

![](17665.gif){#f17665 .embeddedgiffiletemplate height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} The
[SourceMap](sourcemap_property.htm "SourceMap Property (ZIRFL - Grid Analysis)"){#h386472
.jumptemplate target="_self"} property is required when performing an
export, as the SourceMap property is the data source for the export
process.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
