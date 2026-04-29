# CanUndo Property

### Description

The **CanUndo** property indicates whether there are any Modification
Groups that can be undone by the **UndoRedoService**.

### Syntax

object.**CanUndo**

### Elements

**object**

Required. The **UndoRedoService** object.

### DataType

Read-only Boolean

### Remarks

The **CanUndo** property is **False** until a Modification Group has
been created (using the **BeginGroup** and **EndGroup** methods). It
then remains **True** until you redo or clear all of the Modification
Groups. It has a value of **False** if a group is currently active (that
is, between calls to the **BeginGroup** and **EndGroup** methods).
