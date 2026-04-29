#### MFCellValueType Enumeration (Keigan Grid) {#t381087 .heading4}

Each cell making up a map has a location, defined by a row/column pair,
and a data value. The data value can be either fixed-point (Long
integer) or floating-point (Single precision decimal). All cells in a
map must have the same data type. The MFCellValueType enumeration
specifies the data type.

*mfFixed*

The map cell data value is expressed as a fixed-point
[![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} integer value.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*mfFloat*

The map cell data value is expressed as a floating-point
[![](arrowright.gif){#i389144 .expandicon
border="0"}Single](javascript:toggleBlock('389144') "Single"){#h389144
.expandingblocktemplate target="_self"}-precision decimal value.

::: {#d389144 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
