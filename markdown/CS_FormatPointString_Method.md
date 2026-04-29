# FormatPointString Method

### Description

The **FormatPointString** method formats a specified point to produce a
point string. This point string is expressed in the correct unit type(s)
for the given point type.

------------------------------------------------------------------------

**Note:** Unit strings are not appended to or embedded within the point
string.

------------------------------------------------------------------------

### Syntax

object.**FormatPointString(*PointStringType, X, Y, Z, pPointString*)**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

**PointStringType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Type of point string to format. Range includes all
valid *CSPointStringConstants* values.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000094.htm) Select to display values for this
argument.

**X**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** X coordinate of point expressed in the appropriate
computation base unit for the given point type to format.

**Y**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Y coordinate of point expressed in the appropriate
computation base unit for the given point type to format.

**Z**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** Z coordinate of point expressed in the appropriate
computation base unit for the given point type to format.

**pPointString**

***I/O:*** Output ***R/O:*** Required ***DataType:*** String\
***Description:*** Point string returned by the method. The point string
is formatted and expressed in the correct I/O unit(s) for the type of
point. Unit strings are not appended to or embedded in the point string.

### Remarks
