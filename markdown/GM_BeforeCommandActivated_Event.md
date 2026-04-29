# BeforeCommandActivated Event

## 

### Description

The **BeforeCommandActivated** event notifies listeners before the
specified command gets activated (or reactivated).

### Syntax

object\_**BeforeCommandActivated(*progId*)**

### Elements

**object**

Required. The **Application** object.

**progId**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: Indicates the programmatic identifier of the command
that has been activated or reactivated.

### Return Value

None

### Remarks

This event is fired only for Modal and Modeless commands. It is not
called for Toggle commands. When a new command is invoked while another
Modeless command is active, then BeforeCommandActivated is called for
the new command. When the newly activated command finishes processing,
the BeforeCommandActivated event is called for the original Modeless
command.

This can also be used as a means to know when another command is
becoming inactive.
