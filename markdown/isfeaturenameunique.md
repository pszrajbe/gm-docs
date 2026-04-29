##### IsFeatureNameUnique Method (MFStudyArea - Grid Analysis) {#t380774 .heading5}

The IsFeatureNameUnique method, given a proposed Feature name, checks
the collection to determine whether the name is in use. If it is being
used, \"False\" is returned to the caller; if it is not being used,
\"True\" is passed to the caller.

## Syntax {#p34837138 .heading2 fragmentid="5002"}

`object.IsFeatureNameUnique(FeatureName)`{.monospace}

## Elements {#p34837140 .heading2 fragmentid="321635"}

**object**

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object

**FeatureName**

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} defining the proposed Feature
name.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p34837145 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
