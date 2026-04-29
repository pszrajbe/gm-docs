# DockableControlGotFocus Event

### Description

The **DockableControlGotFocus** event notifies listeners that the
DockableControl has received focus.

### Syntax

object\_**DockableControlGotFocus(*dockableControl*)**

### Elements

**object**

Required. The **Application** object.

**dockableControl**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the DockableControl object
which has just received focus.

### Return Value

None

### Remarks

This is a Windows event that is being passed on to the commands. This
operation cannot be canceled. Naming conventions are the same as in VB.
This event will be fired if either the control or the container receives
focus.
