##### DefineNew Method (StudyArea - Grid Analysis) {#t380625 .heading5}

The DefineNew method defines and creates a new Study Area.

## Syntax {#p34451488 .heading2 fragmentid="5002"}

`object.DefineNew(preferredStudyAreaName, studyAreaResolution, studyAreaCoordSystem, northExtent, southExtent, eastExtent, westExtent, targetConnection)`{.monospace}

## Elements {#p34451490 .heading2 fragmentid="321635"}

*object*

Required. The
[StudyArea](studyarea_object.htm "StudyArea Object (Grid Analysis)"){#h382939
.jumptemplate target="_self"} object.

*preferredStudyAreaName*

A [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} that defines a preferred Study
Area name. Note: A check is done on this string to ensure that is does
not exceed 255 characters and that the string provided is unique within
the targetConnection. If the name is not unique, an underbar (\_) with
an ascending number (starting at 1) is appended on to the end of the
string.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*studyAreaResolution*

The
[MFDistance](mfdistance.htm "MFDistance Object (Keigan Grid)"){#h382980
.jumptemplate target="_self"} object that defines the cell resolution
for the Study Area. Note: This cell resolution will be applied to all
new grid layers in the Study Area.

*studyAreaCoordSystem*

The
[CoordSystem](coordsystem_gg_mfsupportlib_mfstudyareaobject_p.htm "CoordSystem Property (MFStudyArea - Grid Analysis)"){#h382981
.jumptemplate target="_self"} property that assigns a coordinate system
(Projection Information) to the resulting Study Area.

northExtent

A [![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"} that defines the northern-most
extent of the bounding box that makes up the resulting Study Area. This
coordinate value must conform to the projection parameters used in the
coordinate system (studyAreaCoordSystem) argument.

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

southExtent

A [![](arrowright.gif){#i382960_2 .expandicon
border="0"}Double](javascript:toggleBlock('382960_2') "Double"){#h382960_2
.expandingblocktemplate target="_self"} that defines the southern-most
extent of the bounding box that makes up the resulting Study Area. This
coordinated value must conform to the projection parameters used in the
coordinate system (studyAreaCoordSystem) argument.

::: {#d382960_2 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

eastExtent

A [![](arrowright.gif){#i382960_3 .expandicon
border="0"}Double](javascript:toggleBlock('382960_3') "Double"){#h382960_3
.expandingblocktemplate target="_self"} that defines the eastern-most
extent of the bounding box that makes up the resulting Study Area. This
coordinated value must conform to the projection parameters used in the
coordinate system (studyAreaCoordSystem) argument.

::: {#d382960_3 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

westExtent

A [![](arrowright.gif){#i382960_4 .expandicon
border="0"}Double](javascript:toggleBlock('382960_4') "Double"){#h382960_4
.expandingblocktemplate target="_self"} that defines the western-most
extent of the bounding box that makes up the resulting Study Area. This
coordinated value must conform to the projection parameters used in the
coordinate system (studyAreaCoordSystem) argument.

::: {#d382960_4 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

*targetConnection*

The
[MFConnection](mfconnection.htm "MFConnection Object (Grid Analysis)"){#h382982
.jumptemplate target="_self"} object that specifies the connection for
storing the Study Area metadata.

## Return Type {#p34451509 .heading2 fragmentid="267772"}

[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"}

## Remarks {#p34451511 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
