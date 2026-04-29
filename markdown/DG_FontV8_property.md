# Font Property

### Description

The **Font** property specifies either the font number or the font name
to set when exporting text or symbol elements. You can specify the font
number index of type Long or you can specify a font name of type BSTR.
If a font name is specified, the resource file must be specified using
the **ResourceFileName** property. The default value is 0 (VT_I2).

The valid range is 0-255 if a font number is specified.

### Syntax

object.**Font**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read/Write Variant (VT_I2 or VT_BSTR)

### Remarks
