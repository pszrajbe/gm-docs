# ForceReadOnly Property

### Description

The **ForceReadOnly** property influences the value of the Updatable
property on the output recordset.

### Syntax

object.**ForceReadOnly**

### Elements

**object**

Required. The **SchemaProjectionPipe** object.

### DataType

Read-Write Boolean

### Remarks

If set to False, the output recordset inherits the Updatable property
from the input recordset (may be either True or False). If set to True,
the output recordset will have its Updatable property set to False
regardless of the value of the Updatable property on the input
recordset.

The default value is False.
