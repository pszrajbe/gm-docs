##### GetUniqueFeatureName Method (MFStudyArea - GeoMedia Grid) {#t380772 .heading5}

The GetUniqueFeatureName method, given a proposed Feature name, checks
the collection to determine whether the name is in use. If it is being
used, a unique name is created by appending an underscore and the first
(i.e., lowest value) available integer. The resulting character string
is returned.

## Syntax {#p35431786 .heading2 fragmentid="5002"}

`object.GetUniqueFeatureName(PreferredFeatureName)`{.monospace}

## Elements {#p35431788 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} object

*PreferredFeatureName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} defining the proposed Feature
name.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p35431793 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
