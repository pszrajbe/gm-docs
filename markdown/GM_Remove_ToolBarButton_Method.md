# Remove (ToolBarButton) Method

### Description

The **Remove** method removes the specified **ToolBarButton** object
from the collection. The object's index number is required input for
this method to identify the object to remove.

### Syntax

object.**Remove(*nIndex*)**

### Elements

**object**

Required. The **ToolBarButtons** object.

**nIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The index number of the object to remove.

### Remarks

For built-in (**BuiltIn** property is **True**) **ToolBar** objects,
removing the last command button is not allowed. If attempted, the
toolbar and its **ToolBarButtons** collection will remain the same.

For non-built-in (**BuiltIn** property is **False**) **ToolBar**
objects, removing the last command button results in a single
*separator* (**ToolBarButton** object with **CommandID** value of **0**)
being left in the **ToolBarButtons** collection.
