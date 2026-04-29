# ProjSpace Property

### Description

The **ProjSpace** property returns a **ProjSpace** object that handles
the setting and retrieving of parameters used to define the projection
reference space within the **RefSpaceMgr** object.

### Syntax

object.**ProjSpace**

### Elements

**object**

Required. The **RefSpaceMgr** object.

### DataType

Read-only reference to an otherwise editable **ProjSpace** object

### Remarks

The **ProjSpace** object obtained by this property is automatically
created and maintained by the **RefSpaceMgr** object, which also
persists the **ProjSpace**.
