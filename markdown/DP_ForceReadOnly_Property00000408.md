# ForceReadOnly Property

### Description

The **ForceReadOnly** property influences the value of the DataUpdatable
property on the output field.

### Syntax

object.**ForceReadOnly**

### Elements

**object**

Required. The **FieldDefinition** object.

### DataType

Read-Write Boolean

### Remarks

If set to False, the output field inherits the DataUpdatable property
from the input field (may be either True or False). If set to True, the
output field will have its DataUpdatable property set to False
regardless of the value of the DataUpdatable property on the input
field.

The default value is False.
