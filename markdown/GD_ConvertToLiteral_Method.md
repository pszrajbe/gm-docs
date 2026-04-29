# ConvertToLiteral Method

### Description

The **ConvertToLiteral** method converts a data value to a literal
string that represents the value in a format that the data server
recognizes.

The type of the data value is assumed to match the type of the
**GField** for which the extension is implemented. The input data value
must be convertible to the native data type for the **GField**. For best
results, it should be presented in that type.

The following table defines the VARIANT type that matches each GDO
**GField** type:

  ----------------- -------------------
  GDO GField Type   VARIANT Data Type
  gdbByte           VT_UI1
  gdbInteger        VT_I2
  gdbLong           VT_I4
  gdbSingle         VT_R4
  gdbDouble         VT_R8
  gdbText           VT_BSTR
  gdbMemo           VT_BSTR
  gdbCurrency       VT_CY
  gdbDate           VT_DATE
  gdbBoolean        VT_BOOLEAN
  gdbLongBinary     N/A
  gdbGraphic        N/A
  gdbSpatial        N/A
  ----------------- -------------------

### Syntax

object.**ConvertToLiteral(*DataValue*)**

### Elements

**object**

Required. The **LiteralConversion** interface.

**DataValue**

***I/O***: Input ***R/O:*** Required ***DataType:*** VARIANT\
***Description:*** A data value to be converted.

### Return Value

***DataType:*** BSTR \*\
***Description:*** The equivalent literal string.

### Remarks

For text fields (*gdbMemo* or *gdbText*), this method converts from a
raw string value to a properly decorated literal string in a format that
the data server recognizes. The string value provided should contain
exactly the required value. There should be enclosing quotes only if
they are part of the value; if the value contains embedded quotes, these
should be unadorned (that is, it should not contain additional quotes or
other escape characters). The returned literal string will contain
enclosing quotes, and embedded quotes will be properly decorated with
escape characters as necessary.
