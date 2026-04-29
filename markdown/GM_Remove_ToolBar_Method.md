# Remove (ToolBar) Method

### Description

The **Remove** method removes the specified **ToolBar** object from the
collection. The object's index number or name is required input for this
method to identify the object to remove.

### Syntax

object.**Remove(*vIndex*)**

### Elements

**object**

Required. The **ToolBars** object.

**vIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Long or String\
***Description***: The index number or name of the object to remove.

### Remarks

ToolBar objects with a **BuiltIn** property value of **True** cannot be
removed from the **ToolBars** collection.
