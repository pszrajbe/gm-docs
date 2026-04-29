# RedoDescription Property

### Description

The **RedoDescription** property describes the type Redo Action for the
next Modification Group that can be redone.

### Syntax

object.**RedoDescription**

### Elements

**object**

Required. The **UndoRedoService** object.

### DataType

Read-only String

### Remarks

This property is set during the **BeginGroup** method and has the same
value as the second argument passed into the **BeginGroup** method. If
the **CanRedo** property has a value of **False**, then the
**RedoDescription** property has a value of **Null**.
