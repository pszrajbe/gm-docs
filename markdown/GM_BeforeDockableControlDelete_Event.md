# BeforeDockableControlDelete Event

### Description

The **BeforeDockableControlDelete** event notifies listeners that the
DockableControl is preparing to delete.

### Syntax

object\_**BeforeDockableControlDelete(*dockableControl, cancel*)**

### Elements

**object**

Required. The **Application** object.

**dockableControl**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the DockableControl object
which is to be deleted.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks
