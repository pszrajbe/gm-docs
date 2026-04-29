##### CommentPropertyParameter Method (MFMap - Keigan Grid) {#t381386 .heading5}

The CommentPropertyParameter method records in the comment file the
name(s) and value(s) of parameters used to create the map.

## Syntax {#p35217980 .heading2 fragmentid="5002"}

`object.CommentPropertyParameter(Name,Value)`{.monospace}

## Elements {#p35217982 .heading2 fragmentid="321635"}

*object*

Required. The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object.

*Name*

Required. [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"}.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*Value*

Required. [![](arrowright.gif){#i389268 .expandicon
border="0"}Variant](javascript:toggleBlock('389268') "Variant"){#h389268
.expandingblocktemplate target="_self"}.

::: {#d389268 .expandingblock style="display:none"}
The Variant data type can store numbers, strings of text, dates and
times, or the Null value. If you perform arithmetic operations on a
Variant, or use a Variant in an arithmetic function, the variable must
contain a valid number. If you\'re concatenating strings, use the &
operator instead of the + operator. A Variant variable has the Empty
value before it\'s assigned a value. The Empty value is a special value
different from 0, a zero-length string, or the Null value. The Empty
value disappears as soon as any value is assigned to a Variant variable.
:::

## Remarks {#p35217989 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
