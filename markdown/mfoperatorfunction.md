#### MFOperatorFunction Enumeration (Keigan Grid) {#t381870 .heading4}

The MFOperatorFunction enumeration specifies the mathematical or logical
function that is evaluated by the method. At least one operand must be
of type [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"}.

*mfAbs*

Takes one operand of type MFMap. The data values of the result map are
equal to the absolute value of the input map values.

*mfAdd*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal, in the first
case, to the sum of the values of the corresponding cells, or, in the
second case, to the sum of cell data value plus the input constant.

*mfAnd*

Takes two operands of type MFMap. The data values of the result map are
equal to 1 when the values of the corresponding cells of both input maps
are non-Void , and non-zero, and equal to zero when the values of the
corresponding cells are non-[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}, and at least one of the values
is zero.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfArcCos*

Takes one operand of type MFMap. The data values of the result map are
equal to the arc cosine of the input map values.

*mfArcSin*

Takes one operand of type MFMap. The data values of the result map are
equal to the arcsine of the input map values.

*mfArcTan*

Takes one operand of type MFMap. The data values of the result map are
equal to the arc tangent of the input map values.

*mfAvg*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal, in the first
case, to the numerical mean of the values of the corresponding cells,
or, in the second case, to the numerical mean of the cell value and the
input constant. If either input value is Void, the corresponding cell of
the output map will have value Void.

*mfAvgNV*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal, in the first
case, to the numerical mean of the values of the corresponding cells,
or, in the second case, to the numerical mean of the cell value and the
input constant. If either input value is Void, the Void value is ignored
for purposes of computing the average.

*mfCos*

Takes one operand of type MFMap. The data values of the result map are
equal to the cosine of the input map values.

*mfCount*

Takes one operand of type MFMap. The data values of the result map are
equal to the cell count of the input map.

*mfDivide*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal, in the first
case, to the quotient of the values of the corresponding cells, or, in
the second case, to the quotient of cell data value and the input
constant.

*mfEqual*

Takes two operands of type MFMap. The data values of the result map are
equal to one when the values of the corresponding cells of the input
maps are equal, and are equal to zero otherwise.

*mfExp*

Takes one operand of type MFMap. The data values of the result map are
equal to e raised to the power of the input map values.

*mfFlt*

Takes one operand of type MFMap. The data values of the result map are
converted to floating-point numbers of type
[![](arrowright.gif){#i389144 .expandicon
border="0"}Single](javascript:toggleBlock('389144') "Single"){#h389144
.expandingblocktemplate target="_self"}.

::: {#d389144 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

*mfGreaterOrEqual*

Takes two operands of type MFMap. The data values of the result map are
equal to one when the values of the first map are greater than or equal
to the values of the corresponding cells of the second map, and are
equal to zero otherwise.

*mfGreaterThan*

Takes two operands of type MFMap. The data values of the result map are
equal to one when the values of the first map are greater than the
values of the corresponding cells of the second map, and are equal to
zero otherwise.

*mfLessOrEqual*

Takes two operands of type MFMap. The data values of the result map are
equal to one when the values of the first map are less than or equal to
the values of the corresponding cells of the second map, and are equal
to zero otherwise.

*mfLessThan*

Takes two operands of type MFMap. The data values of the result map are
equal to one when the values of the first map are less than the values
of the corresponding cells of the second map, and are equal to zero
otherwise.

*mfLog*

Takes one operand of type MFMap. The data values of the result map are
equal to the natural logarithm of the input map values.

*mfLog10*

Takes one operand of type MFMap. The data values of the result map are
equal to the base-ten logarithm of the input map values.

*mfMax*

Takes two operands of type MFMap. The data value for each cell of the
result map is the largest data value for that cell. If either input
value is [![](arrowright.gif){#i388396_2 .expandicon
border="0"}Void](javascript:toggleBlock('388396_2') "Void"){#h388396_2
.expandingblocktemplate target="_self"} , the corresponding cell of the
output map will have value [![](arrowright.gif){#i388396_3 .expandicon
border="0"}Void](javascript:toggleBlock('388396_3') "Void"){#h388396_3
.expandingblocktemplate target="_self"} .

::: {#d388396_3 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

::: {#d388396_2 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfMaxNV*

Takes two operands of type MFMap. The data value for each cell of the
result map is the largest data value for that cell. If either input
value is Void , the Void value is ignored, and the output value is equal
to the non-[![](arrowright.gif){#i388396_4 .expandicon
border="0"}Void](javascript:toggleBlock('388396_4') "Void"){#h388396_4
.expandingblocktemplate target="_self"} input value.

::: {#d388396_4 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfMin*

Takes two operands of type MFMap. The data value for each cell of the
result map is the smallest data value for that cell. If either input
value is Void , the corresponding cell of the output map will have value
[![](arrowright.gif){#i388396_5 .expandicon
border="0"}Void](javascript:toggleBlock('388396_5') "Void"){#h388396_5
.expandingblocktemplate target="_self"} .

::: {#d388396_5 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfMinNV*

Takes two operands of type MFMap. The data value for each cell of the
result map is the smallest data value for that cell. If either input
value is Void , the Void value is ignored, and the output value is equal
to the non-[![](arrowright.gif){#i388396_6 .expandicon
border="0"}Void](javascript:toggleBlock('388396_6') "Void"){#h388396_6
.expandingblocktemplate target="_self"} input value.

::: {#d388396_6 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfMultiply*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal, in the first
case, to the product of the values of the corresponding cells, or, in
the second case, to the product of cell data value and the input
constant.

*mfNegative*

Takes one operand of type MFMap. The data values of the result map are
equal to the values of the input map multiplied by negative one.

*mfNot*

Takes one operand of type MFMap. The data values of the result map are
equal to one when the values of the corresponding cells are zero, and
equal to zero when the values of the corresponding cells are non-zero.

*mfNotEqual*

Takes two operands of type MFMap. The data values of the result map are
equal to one when the values of the corresponding cells of the input
maps are not equal, and are equal to zero otherwise.

*mfOr*

Takes two operands of type MFMap. The data values of the result map are
equal to one when the values of the corresponding cells of both input
maps are non-[![](arrowright.gif){#i388396_7 .expandicon
border="0"}Void](javascript:toggleBlock('388396_7') "Void"){#h388396_7
.expandingblocktemplate target="_self"}, and at least one is non-zero,
and equal to zero when both of the values are zero.

::: {#d388396_7 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfPower*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal to the values
of the first map raised to the power of either the second input map
value or the input constant.

*mfPrec*

Takes two operands, one of type MFMap and one constant. The data values
of the result map are equivalent to the data values of the input map,
with the number of decimal places precision specified by the input
constant.

*mfRemainder*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal, in the first
case, to the integer remainder after the values of the first map are
divided by the values of the second map, or, in the second case, to the
integer remainder when the cell data values are divided by the input
constant.

*mfSin*

Takes one operand of type MFMap. The data values of the result map are
equal to the sine of the input map values.

*mfSubtract*

Takes two operands, either both of type MFMap or one of type MFMap and
one constant. The data values of the result map are equal, in the first
case, to the difference of the values of the corresponding cells, or, in
the second case, to the difference of cell data value and the input
constant.

*mfTan*

Takes one operand of type MFMap. The data values of the result map are
equal to the tangent of the input map values.

*mfTrunc*

Takes one operand of type MFMap. The data values of the result map are
converted to fixed-point numbers of type [![](arrowright.gif){#i388223
.expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} .

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
