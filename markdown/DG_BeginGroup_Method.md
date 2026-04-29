# BeginGroup Method

### Description

The **BeginGroup** method creates a new Modification Group and causes
the **UndoRedoService** to begin storing information about all
subsequent database modifications necessary to undo them.

### Syntax

object.**BeginGroup(*UndoDescription, RedoDescription*)**

### Elements

**object**

Required. The **UndoRedoService** object.

**UndoDescription**

***I/O***: Input ***R/O***: Optional ***DataType***: String\
***Description***: A String identifying the type of operation that can
be undone.

**RedoDescription**

***I/O***: R/O: Optional ***DataType:*** String\
***Description:*** A String identifying the type of operation that can
be redone.

### Remarks

Information necessary to undo each database modification is stored until
you call the **EndGroup** method. A single Modification Group stores all
database modifications made between calls to the **BeginGroup** and
**EndGroup**. You can undo these modifications by calling the **Undo**
method.

The **UndoDescription** and **RedoDescription** properties store two
String arguments that rpovide information about the action. They are
separate arguments because an application may display menu entries for
**Undo** and **Redo** commands that describe the next available undo or
redo operations, respectively. The application can use the
**UndoDescription** and **RedoDescription** properties for the menu
text.
