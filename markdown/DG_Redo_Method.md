# Redo Method

### Description

The **Redo** method causes the **UndoRedoService** to redo database
modifications that were undone by a call to the **Undo** method.

### Syntax

object.**Redo()**

### Elements

**object**

Required. The **UndoRedoService** object.

### Remarks

All database modifications within the last undone Modification Group
will be redone. If there are no undone groups, then **Redo** will not do
anything.
