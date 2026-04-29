# DistanceType Property

### Description

The **Distance Type** property sets or gets the operator used to
determine if the buffers should be generated using a constant distance
or a variable distance based on a specified field in the input
recordset.

### Syntax

object.**Distance Type**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write Short

### Remarks

This property is required before the **OutputRecordset** can be
referenced. The following constants may be used for this property:

- *gmbzConstantDistance* = 1
- *gmbzVariableDistance* = 2

The default value for this property is *gmbzConstantDistance*.
