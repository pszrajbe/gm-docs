# OverrideCommand Event

### Description

The **OverrideCommand** event notifies listeners that a command is
preparing to invoke, and provides the opportunity to override the
command.

### Syntax

object\_**OverrideCommand(*progID, cancel*)**

### Elements

**object**

Required. The **Application** object.

**progID**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The name of the command that is preparing to execute.

**cancel**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wants to
stop this operation (not run the specified command). A value of False
indicates that the event handler wants to continue this operation (run
the specified command). The default value is False.

### Return Value

None

### Remarks

If there are multiple event handlers and one of them sends back a value
of True for the *cancel* parameter, all subsequent event handlers are
not executed.
