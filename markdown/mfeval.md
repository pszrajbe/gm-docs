##### MFEval Method (MFMathematics - Keigan Grid) {#t381887 .heading5}

The MFEval method returns the
[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} object resulting from applying the specified
mathematical or logical function to the map(s) and/or value(s)
specified.

## Syntax {#p35261039 .heading2 fragmentid="5002"}

`object.MFEval(Operand1,OperatorFunction,Operand2)`{.monospace}

## Elements {#p35261041 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMathematics](mfmathematics.htm "MFMathematics Object (Keigan Grid)"){#h384871
.jumptemplate target="_self"} object.

*Operand1*

Required. The variant defining the first operand; it can be an
[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954_2 .jumptemplate
target="_self"} object or a [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} or [![](arrowright.gif){#i389144
.expandicon
border="0"}Single](javascript:toggleBlock('389144') "Single"){#h389144
.expandingblocktemplate target="_self"} value, depending on the function
being evaluated.

::: {#d389144 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*OperatorFunction*

Required. The
[MFOperatorFunction](mfoperatorfunction.htm "MFOperatorFunction Enumeration (Keigan Grid)"){#h384894
.jumptemplate target="_self"} type defining the mathematical or logical
function that is being evaluated.

*Operand2*

Optional. The variant defining the second operand; it can be an
[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954_3 .jumptemplate
target="_self"} object or a [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} or
[![](arrowright.gif){#i389144_2 .expandicon
border="0"}Single](javascript:toggleBlock('389144_2') "Single"){#h389144_2
.expandingblocktemplate target="_self"} value, depending on the function
being evaluated.

::: {#d389144_2 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35261050 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
