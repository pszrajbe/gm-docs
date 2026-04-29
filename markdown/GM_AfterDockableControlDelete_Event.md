# AfterDockableControlDelete Event

### Description

The **AfterDockableControlDelete** event notifies listeners that the
DockableControl has been deleted.

### Syntax

object\_**AfterDockableControlDelete(*dockableControl, canceled*)**

### Elements

**object**

Required. The **Application** object.

**dockableControl**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the DockableControl object.
This pointer will only be populated if the Delete operation was cancled.
Otherwise, it will be null.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that Delete operation was terminated, so
any unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterDockableControlDelete** event is called for each
**BeforeDockableControlDelete**, regardless of whether the operation was
canceled.
