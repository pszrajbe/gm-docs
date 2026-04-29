# BlockScaleFactor Property

### Description

The **BlockScaleFactor** property specifies the scaling factor to apply
to the block. If a scale factor is between 0-1, the size is decreased.
If a scale factor is 1, the size is unchanged from the block definition.
If a scale factor is greater than 1, the size is increased. Any numeric
value greater than 0 is valid.

### Syntax

object.**BlockScaleFactor**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Variant (VT_R8)

### Remarks

The default value is 1.0.
