# AfterDockableControlShow Event

### Description

The **AfterDockableControlShow** event notifies listeners that the
DockableControl has displayed.

### Syntax

object\_**AfterDockableControlShow(*dockableControl, canceled*)**

### Elements

**object**

Required. The **Application** object.

**dockableControl**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the DockableControl object
which has just been displayed.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that Show operation was terminated, so any
unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterDockableControlShow** event is called for each
**BeforeDockableControlShow**, regardless of whether the operation was
canceled.
