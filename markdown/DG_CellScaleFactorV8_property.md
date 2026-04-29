# CellScaleFactor Property

### Description

The **CellScaleFactor** property specifies the scaling factor to apply
to the cell. If a scale factor is between 0-1, the size is decreased. If
a scale factor is 1, the size is unchanged from the cell definition. If
a scale factor is greater than 1, the size is increased. Any numeric
value greater than or equal to 0.0001 is valid.

### Syntax

object.**CellScaleFactor**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read-Write Variant (VT_R8)

### Remarks

The default value is 1.0.
