# Color Property

### Description

The **Color** property specifies the value of the IGDS color index
number to be used when writing IGDS elements to the design file. Valid
range is 0-255. The default value is 0.

This property can be a numeric value (within the valid range) or a field
name of numeric type from the input recordset (the field value is used
when exporting the geometry). If the field value is out of the valid
range, the value defaults to 0.

### Syntax

object.**Color**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write Variant (VT_UI1 or VT_BSTR)

### Remarks

Valid Variant types are Byte, Integer, and Long.
