# Style Property

### Description

The **Style** property specifies the value of the standard line style.
The valid range is 0-7. The default value is 0 (VT_I2).

This property can be a numeric value (within the valid range) or a field
name of numeric type from the input recordset (the field value is used
while exporting the geometry). If the field value is out of the valid
range, the value defaults to 0.

### Syntax

object.**Style**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read-Write Variant (VT_I2 or VT_BSTR)

### Remarks
