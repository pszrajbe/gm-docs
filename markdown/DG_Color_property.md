# Color Property

### Description

The **Color** property specifies the value of the color index number to
be used when writing elements to the design file. The valid range is
0-255. The default value is 0 (VT_I2).

This property can be a numeric value (within the valid range) or a field
name of numeric type from the input recordset (the field value is used
while exporting the geometry). If the field value is out of the valid
range, the value defaults to 0.

### Syntax

object.**Color**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read-Write Variant (VT_I2 or VT_BSTR)

### Remarks
