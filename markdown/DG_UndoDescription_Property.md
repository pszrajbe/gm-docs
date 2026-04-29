# UndoDescription Property

### Description

The **UndoDescription** property describes the type Undo Action for the
next Modification Group that can be undone.

### Syntax

object.**UndoDescription**

### Elements

**object**

Required. The **UndoRedoService** object.

### DataType

Read-only String

### Remarks

This property is set during the **BeginGroup** method and has the same
value as the first argument passed into the **BeginGroup** method. If
the **CanUndo** property has a value of **False**, then the
**UndoDescription** property has a value of **Null**.
