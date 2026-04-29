### MFCell Object (Keigan Grid) {#t381122 .heading3}

The MFCell object defines the data value and type of a map cell. It
provides a method to compare the data values of two map cells.

## Properties {#p35166715 .heading2 fragmentid="900"}

- [[Fixed](fixed.htm "Fixed Property (MFCell - Keigan Grid)"){#h383763
  .jumptemplate target="_self"}]{#p35166716}
- [[Float](float.htm "Float Property (MFCell - Keigan Grid)"){#h383764
  .jumptemplate target="_self"}]{#p35166717}
- [[IsVoid](isvoid.htm "IsVoid Property (MFCell - Keigan Grid)"){#h383765
  .jumptemplate target="_self"}]{#p35166718}
- [[ValueType](valuetype_kg_mfenginelib_mfcellobject_p.htm "ValueType Property (MFCell - Keigan Grid)"){#h383766
  .jumptemplate target="_self"}]{#p35166719}

The properties of the MFCell object provide the following information
and controls:

- [The data value of the map cell as a fixed-point number.]{#p35166721}
- [The data value of the map cell as a floating-point
  number.]{#p35166722}
- [A flag indicating whether or not the data value of the map cell is
  \"Void.\"]{#p35166723}
- [The data type assigned to the map with which the MFCell object is
  associated.]{#p35166724}

## Methods {#p35166725 .heading2 fragmentid="58763"}

- [[Void](void.htm "Void Method (MFCell - Keigan Grid)"){#h383767
  .jumptemplate target="_self"}]{#p35166726}
- [[Compare](compare.htm "Compare Method (MFCell - Keigan Grid)"){#h383719
  .jumptemplate target="_self"}]{#p35166727}

The methods of the MFCell object provide the following controls and
information:

- [Set the data value of the map cell to \"Void.\"]{#p35166729}
- [Compare the data value of the map cell with that of another map
  cell.]{#p35166730}

## Remarks {#p35166731 .heading2 fragmentid="146480"}

Throws an error when accessing
[Fixed](fixed.htm "Fixed Property (MFCell - Keigan Grid)"){#h383763_2
.jumptemplate target="_self"},
[Float](float.htm "Float Property (MFCell - Keigan Grid)"){#h383764_2
.jumptemplate target="_self"},
[ValueType](valuetype_kg_mfenginelib_mfcellobject_p.htm "ValueType Property (MFCell - Keigan Grid)"){#h383766_2
.jumptemplate target="_self"} properties of a
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} cell.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
