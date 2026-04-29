# BufferType Property

### Description

The **BufferType** property sets or gets the operator used to determine
which type of buffer to generate around a linear geometry.

### Syntax

object.**BufferType**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write Short

### Remarks

This property is required before the **OutputRecordset** can be
referenced. The following constants may be used for this property:

- *gmbztLinearRoundEnd* - value = 1 : buffer zones will have rounded
  edges
- *gmbztLinearSquareEnd* - value = 2: buffer zones will have square
  edges

If an invalid buffer type is set, an error will result.
