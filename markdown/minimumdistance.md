##### MinimumDistance Property (MFProfile - Keigan Grid) {#t382322 .heading5}

Profiles are determined by comparing the value of each cell with the
values of the two cells on either side of it. Although the Profile
operation can be used on any continuous data set, the most common use is
with elevation data, in which case the difference in cell values is a
difference in elevation. The MinimumDistance property defines the
minimum difference between values that is considered \"non-flat.\" The
units specified for the MinimumDistance property must be compatible with
the data units of the map specified by the
[SourceMap](sourcemap_kg_operationlibs_mfprofileobject_p.htm "SourceMap Property (MFProfile - Keigan Grid)"){#h385584
.jumptemplate target="_self"} property.

## Syntax {#p35334714 .heading2 fragmentid="5002"}

`object.MinimumDistance`{.monospace}

## Elements {#p35334716 .heading2 fragmentid="321635"}

*object*

Required. The
[MFProfile](mfprofile.htm "MFProfile Object (Keigan Grid)"){#h384932
.jumptemplate target="_self"} object.

## DataType {#p35334719 .heading2 fragmentid="417352"}

[MFDistance](mfdistance.htm "MFDistance Object (Keigan Grid)"){#h382980
.jumptemplate target="_self"}.

## Remarks {#p35334721 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
