# AfterDockableControlNew Event

### Description

The **AfterDockableControlNew** event notifies listeners that a new
DockableControl has been created.

### Syntax

object\_**AfterDockableControlNew(*dockableControl, canceled*)**

### Elements

**object**

Required. The **Application** object.

**dockableControl**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the DockableControl object
which has just been created. This is null if the operation was canceled.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that new operation was terminated, so any
unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterDockableControlNew** event is called for each
**BeforeDockableControlNew**, regardless of whether the operation was
canceled.
