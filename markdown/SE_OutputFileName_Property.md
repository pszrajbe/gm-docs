# OutputFileName Property

### Description

The **OutputFileName** property specifies the name of the output raster
file to be generated.

### Syntax

object.**OutputFileName**

### Elements

**object**

Required. The **RenderToRasterFileService** object.

### DataType

Read/Write String

### Remarks

This property must be a valid filename. If the file already exists, it
is overwritten. This property is required before the **Execute** method
can be called. There is no default value.
