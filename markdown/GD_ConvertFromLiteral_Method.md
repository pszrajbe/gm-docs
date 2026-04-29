# ConvertFromLiteral Method

### Description

The **ConvertFromLiteral** method converts a literal string to a VARIANT
that contains the equivalent value.

The type of the VARIANT that is returned will match the type of the
**GField** (see the table in **ConvertToLiteral**).

### Syntax

object.**ConvertFromLiteral(*LiteralString*)**

### Elements

**object**

Required. The **LiteralConversion** interface.

**LiteralString**

***I/O***: Input ***R/O:*** Required ***DataType:*** BSTR\
***Description:*** A literal string to be converted.

### Return Value

***DataType:*** VARIANT \*\
***Description:*** The equivalent data value.

### Remarks

For text fields (*gdbMemo* or *gdbText*), the literal string provided to
this method should contain enclosing quotes (or other appropriate
delimiters) and should decorate embedded quotes with escape characters,
as necessary. The returned string will contain the raw data value
without enclosing quotes or decoration for embedded quotes.
