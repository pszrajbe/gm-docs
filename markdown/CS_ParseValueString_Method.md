# ParseValueString Method

### Description

The **ParseValueString** method parses the given value string to produce
a computational base value. This method assumes that the value string is
expressed in the correct unit type for the type returned.

------------------------------------------------------------------------

**Note:** Do not append units to the input value string.

------------------------------------------------------------------------

### Syntax

object.**ParseValueString(*ValueStringType, ValueString, pValue*)**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

**ValueStringType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Type of value string to parse. Range includes all
valid *CSValueStringConstants* values.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000101.htm) Select to display values for this
argument.

**ValueString**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Value string to parse. Express the value string to
parse in the correct unit for the type of return value. Do not append
units to the value string.

**pValue**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Value expressed in the appropriate computation base
unit for the given value type parsed.

### Remarks

Possible value strings include projection X and Y; longitude; latitude;
geocentric X, Y, and Z; paper X and Y; height; paper height; Z height
(local space rectangular system); distance; paper distance; angle;
azimuth; bearing; area; paper area; volume; paper volume; and time.
Parsing a given character string representing a value includes the
following:

Accounting for projection quadrant option for projection X and Y values

Accounting for geographic hemisphere option for longitude and latitude
values

Accounting for azimuth start and direction for azimuth values

Accounting for special formatting for bearing values

Converting the character string to a double precision value

Performing a unit conversion between input/output unit and computational
base unit
