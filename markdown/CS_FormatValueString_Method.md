# FormatValueString Method

### Description

The **FormatValueString** method formats the given value to produce a
value string. This value string is expressed in the correct unit type
for the given value type. Unit strings are not appended to the produced
value string.

### Syntax

object.**FormatValueString(*ValueStringType, Value, pValueString*)**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

**ValueStringType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant
***Description:*** Type of value string to format. Range includes all
valid *CSValueStringConstants* values.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000101.htm) Select to display values for this
argument.

**Value**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double
***Description:*** Value expressed in the appropriate computation base
unit for the given value type to format.

**pValueString**

***I/O:*** Output ***R/O:*** Required ***DataType:*** String
***Description:*** Value string returned by the method. The value string
is formatted and expressed in the correct I/O unit for the type of
value. Unit strings are not appended to the value string.

### Remarks
