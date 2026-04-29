# AfterDockableControlHide Event

### Description

The **AfterDockableControlHide** event notifies listeners that the
DockableControl is hidden.

### Syntax

object\_**AfterDockableControlHide(*dockableControl, canceled*)**

### Elements

**object**

Required. The **Application** object.

**dockableControl**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the DockableControl object
which has just been hidden.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that Hide operation was terminated, so any
unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterDockableControlHide** event is called for each
**BeforeDockableControlHide**, regardless of whether the operation was
canceled.
