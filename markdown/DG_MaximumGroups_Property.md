# MaximumGroups Property

### Description

The **MaximumGroups** property specifies the number of Modification
Groups maintained by the **UndoRedoService**. As a result, this property
sets a limit on the number of Modification Groups that can be undone.

### Syntax

object.**MaximumGroups**

### Elements

**object**

Required. The **UndoRedoService** object.

### DataType

Read-Write Long

### Remarks

The default value is --1. This means that the number of Modification
Groups maintained by the **UndoRedoService** object is unlimited (except
by the resources of the local machine). If the value is set to any
positive number, the number of existing Modification Groups maintained
by the **UndoRedoService** is set to the specified value.

If the specified value is less than the current value, then the service
reduces the number of existing Modification Groups to the specified
number. This is done by discarding as many existing Modification Groups
as necessary beginning with the least recently created Modification
Group. If the number of existing Modification Groups is equal to
**MaximumGroups** property and you create another Modification Group,
then the the servuice discards the least recently created Modification
Group to make room for the new one. A value of 0 (Zero) clears all
Modification Groups in the **UndoRedoService**.
