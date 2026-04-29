# ParsePointString Method

### Description

The **ParsePointString** method parses the given point string to produce
a point in computational base units. This function assumes that the
point string is expressed in the correct unit type(s) for the given
point type. Units should not be appended to or embedded in the input
point string.

### Syntax

object.**ParsePointString(*PointStringType, PointString, pX, pY, pZ*)**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

**PointStringType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Type of point string to parse. Range includes all
valid *CSPointStringConstants* values.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000094.htm) Select to display values for this
argument.

**PointString**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Point string to parse. Express the point string in
the correct unit type(s) for the given point type. Do not append or
embed units in the point string being parsed.

**pX**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** X coordinate of point expressed in the appropriate
computation base unit for the given point type parsed.

**pY**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Y coordinate of point expressed in the appropriate
computation base unit for the given point type parsed.

**pZ**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** Z coordinate of point expressed in the appropriate
computation base unit for the given point type parsed.

### Remarks

Possible point strings include strings representing geographic,
projection, geocentric, paper, and local space rectangular coordinates.
Parsing a given character string representing a point includes the
following:

Accounting for coordinate ordering for geographic point strings

Accounting for geographic hemisphere option for geographic point strings

Accounting for projection quadrant option for projection point strings

Converting the character string to a set of double precision values

Performing a unit conversion between input/output unit and computational
base unit
