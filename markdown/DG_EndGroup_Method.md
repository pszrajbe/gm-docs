# EndGroup Method

### Description

The **EndGroup** method closes the current Modification Group created by
the **BeginGroup** method and causes the **UndoRedoService** to stop
storing information about database modifications.

### Syntax

object.**EndGroup(*SaveGroup*)**

### Elements

**object**

Required. The **UndoRedoService** object.

**SaveGroup**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: The **SaveGroup** parameter specifies whether to keep
the group created by the previous call to the **BeginGroup** method

### Remarks

If the **SaveGroup** parameter is **True**, then the Modification Group
stroes all database modifications made since the call to the
**BeginGroup** method. You can undo these modifications with a single
call to the **Undo** method. After calling this property the **CanUndo**
property is **True** and the **CanRedo** property is **False**. The
saved group is the next group that can be undone. Any undone
Modification Groups are cleared and no longer available for undo or
redo.

After saving the Modification Group (if the number of existing Groups
exceeds the value of the **MaximumGroups** property), the service
discards the least recently created group. If the **SaveGroup**
parameter is **False**, then the service clears all database
modifications since the last **BeginGroup** call. You cannot undo these
modifications and the state of the **UndRedoService** is the same as it
was prior to the last call to the **BeginGroup** method. The default
value for the **SaveGroup** parameter is **True**.

If no database modifications occur between calls to **BeginGroup** and
**EndGroup** and the **SaveGroup** parameter is **True**, then the group
is empty.

You must call the **BeginGroup** method before calling the **EndGroup**
method.
