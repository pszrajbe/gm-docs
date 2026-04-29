# CanRedo Property

### Description

The **CanRedo** property indicates whether there are any Modification
Groups that can be redone by the **UndoRedoService**.

### Syntax

object.**CanRedo**

### Elements

**object**

Required. The **UndoRedoService** object.

### DataType

Read-only Boolean

### Remarks

The **CanRedo** property has a value of **False** until you call the
**Undo** method. It then has a value of **True** until you have redone
all undone Modification Groups or until you create another Modification
Group (using the **BeginGroup** and **EndGroup** methods). The
**CanRedo** property has a value of **False** if a group is currently
active (that is, between calls to the **BeginGroup** and **EndGroup**
methods).
