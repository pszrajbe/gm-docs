# FillColor Property

### Description

The **FillColor** property specifies the value of the color index number
to be used to fill the closed elements. The valid values are 0-255. If
no value is specified, the closed elements are written with no fill
information. The default value is VT_EMPTY.

To export the closed elements with the fill information, this property
can be a numeric value (within the range of 0-255) or a field name of
numeric type from the input recordset (the field value is used while
exporting the geometry). If the field value is out of the range of
0-255, the value defaults to 0.

### Syntax

object.**FillColor**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read-Write Variant (VT_I2 or VT_BSTR)

### Remarks
