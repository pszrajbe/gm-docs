# RemoveObject Event

### Description

The **RemoveObject** event notifies listeners (for example, the custom
view) that an object has been removed from **Document.SelectedObjects**.

### Syntax

object\_**RemoveObject(*obj*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**obj**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The object that has been removed from
**DocSelectedObjects** collection of the **Document** object.

### Remarks

The custom view may respond to this event and update its own selected
objects collection to be consistent with the other windows (for example,
the MapWindow and the DataWindow).
