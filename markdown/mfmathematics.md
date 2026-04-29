### MFMathematics Object (Keigan Grid) {#t381885 .heading3}

The MFMathematics object performs mathematical and logical functions on
the data values of one or more
[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} objects. The parameters of the method define the two
operands and the specific function performed on the operands. At least
one of the operands must be a map and the result of the method is always
a map. Depending on the function, a second operand can be named, and
again depending on the function, this operand can be either another map
or a fixed-point or floating-point number.

When both operands are maps, they must have the same cell resolution,
orientation, and at least one cell in common. The result map will have
extent and location equal to that of the intersection of the two input
maps.

A value of [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in an input map will result in a
value of Void for the corresponding cell of the output map with the
following exceptions:

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

- [When the OperatorFunction parameter of the method is set to
  [mfEqual](mfoperatorfunction.htm "MFOperatorFunction Enumeration (Keigan Grid)"){#h384894
  .jumptemplate target="_self"} or
  [mfNotEqual](mfoperatorfunction.htm "MFOperatorFunction Enumeration (Keigan Grid)"){#h384894_2
  .jumptemplate target="_self"} the values of the result map are either
  one or zero. The data values of the result map are equal to one when
  the values of the corresponding cells of the input maps are equal,
  including the case when both maps have value Void for a given cell,
  and are equal to zero otherwise, including the case when one map has
  value Void and the other map has a non-Void value for a given
  cell.]{#p35520927}
- [When the OperatorFunction parameter of the method is set to
  [mfAvgNV](mfoperatorfunction.htm "MFOperatorFunction Enumeration (Keigan Grid)"){#h384894_3
  .jumptemplate target="_self"},
  [mfMaxNV](mfoperatorfunction.htm "MFOperatorFunction Enumeration (Keigan Grid)"){#h384894_4
  .jumptemplate target="_self"}, or
  [mfMinNV](mfoperatorfunction.htm "MFOperatorFunction Enumeration (Keigan Grid)"){#h384894_5
  .jumptemplate target="_self"}, the result map will have a Void value
  only if both input maps had value Void for that particular cell.
  Otherwise, the Void value is ignored.]{#p35520928}

## Properties {#p35520929 .heading2 fragmentid="900"}

- [[MFMathProgressIndicator](mfmathprogressindicator.htm "MFMathProgressIndicator Property (MFMathematics - Keigan Grid)"){#h384895
  .jumptemplate target="_self"}]{#p35520930}

The property of the MFMathematics object provides the following
information and controls:

- [Indicates the computational progress of the operation and allows
  cancellation.]{#p35520932}

## Methods {#p35520933 .heading2 fragmentid="58763"}

- [[MFEval](mfeval.htm "MFEval Method (MFMathematics - Keigan Grid)"){#h389449
  .jumptemplate target="_self"}]{#p35520934}

The MFEval method evaluates the mathematical statement defined by the
parameters of the method.

## Remarks {#p35520936 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
