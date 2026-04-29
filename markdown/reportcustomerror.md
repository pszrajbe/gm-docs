##### ReportCustomError Method (CustomErrors - GeoMedia Grid) {#t380655 .heading5}

The ReportCustomError method reports an error that will be added to the
error collection.

## Syntax {#p34453047 .heading2 fragmentid="5002"}

`object.ReportCustomError(ModuleName,RoutineName,Message,Level)`{.monospace}

## Elements {#p34453049 .heading2 fragmentid="321635"}

*object*

Required. The
[CustomErrors](customerrors.htm "CustomErrors Object (GeoMedia Grid)"){#h383008
.jumptemplate target="_self"} object.

*ModuleName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} identifying the module name of
the error message.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*RoutineName*

Required. The character [![](arrowright.gif){#i382963_2 .expandicon
border="0"}String](javascript:toggleBlock('382963_2') "String"){#h382963_2
.expandingblocktemplate target="_self"} identifying the routine name of
the error message.

::: {#d382963_2 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*Message*

Required. The character [![](arrowright.gif){#i382963_3 .expandicon
border="0"}String](javascript:toggleBlock('382963_3') "String"){#h382963_3
.expandingblocktemplate target="_self"} identifying the message of the
error message.

::: {#d382963_3 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*Level*

Required. The
[ErrorLevel](errorlevel.htm "ErrorLevel Enumeration (GeoMedia Grid)"){#h383019
.jumptemplate target="_self"} value identifying the level of the error
message.

## Remarks {#p34453060 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
