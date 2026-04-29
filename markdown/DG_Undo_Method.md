# Undo Method

### Description

The **Undo** method causes the **UndoRedoService** to restore modified
database records.

### Syntax

object.**Undo()**

### Elements

**object**

Required. The **UndoRedoService** object.

### Remarks

All database modifications made within the current modification group
will be undone. The current modification group is the most recently
created group that has not been undone.
