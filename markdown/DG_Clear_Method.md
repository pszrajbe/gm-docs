# Clear Method

### Description

The **Clear** method clears all Modification Groups stored by the
UndoRedo Service. The **Clear** method clears the UndoRedo stack; if the
stack is then called, the user is not able to undo or redo any editing
performed up to that point. This method does not clear the Modification
log and is different from Modification logging.

### Syntax

object.**Clear()**

### Elements

**object**

Required. The **UndoRedoService** object.

### Remarks

After this method, there are no Modifications Groups that you can undo
or redo. Also, the **Clear** method sets the **CanUndo** and **CanRedo**
properties to **False**.
