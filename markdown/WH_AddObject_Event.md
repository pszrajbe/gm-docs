# AddObject Event

### Description

The **AddObject** event notifies listeners (for example, the custom
view) that an object has been added to **Document.SelectedObjects**.

### Syntax

object\_**AddObject(*obj*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**obj**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The object that has been added into
**DocSelectedObjects** collection of the **Document** object.

### Remarks

The custom view may respond to this event and update its own selected
objects collection to be consistent with the other windows (for example,
the MapWindow and the DataWindow).
