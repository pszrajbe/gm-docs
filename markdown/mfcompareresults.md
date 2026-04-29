#### MFCompareResults Enumeration (Keigan Grid) {#t381090 .heading4}

The MFCompareResults enumeration gives the results of comparing the data
values of two map cells. The
[Compare](compare.htm "Compare Method (MFCell - Keigan Grid)"){#h383719
.jumptemplate target="_self"} method of the
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object is of type MFCompareResults.

*mfCompareEqual*

The data values of the two map cells are equal. This can result when
both map cells have numeric data values or when both map cells have
value \"[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} \" .

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfCompareGreaterThan*

The data value of the current
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953_2
.jumptemplate target="_self"} object is greater than the data value of
the [MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953_3
.jumptemplate target="_self"} object identified by the Cell parameter of
the
[Compare](compare.htm "Compare Method (MFCell - Keigan Grid)"){#h383719_2
.jumptemplate target="_self"} method. Can only occur when both objects
have numeric data values.

*mfCompareLessThan*

The data value of the current MFCell object is less than the data value
of the [MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953_4
.jumptemplate target="_self"} object identified by the Cell parameter of
the
[Compare](compare.htm "Compare Method (MFCell - Keigan Grid)"){#h383719_3
.jumptemplate target="_self"} method. Can only occur when both objects
have numeric data values.

*mfCompareVoid*

The comparison is being made between one map cell with a numeric data
value and another map cell with a data value of
\"[![](arrowright.gif){#i388396_2 .expandicon
border="0"}Void](javascript:toggleBlock('388396_2') "Void"){#h388396_2
.expandingblocktemplate target="_self"} .\"

::: {#d388396_2 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
