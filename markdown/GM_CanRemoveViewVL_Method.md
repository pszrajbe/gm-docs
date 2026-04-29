# CanRemoveView Method

### Description

The **CanRemoveView** method calls the command server\'s
**CanDeactivate** method for all commands that are listening to this
view. The **CanDeactivate** method is called to determine if a modeless
command is ready to deactivate. Usually, this method invokes a dialog
box that prompts the user to decide whether to end the command (and lose
uncommitted work) or prevent initialization of a conflicting command.

### Syntax

object.**CanRemoveView(*pViewWindow*)**

### Elements

**object**

Required. The **GMViewListeners** object.

**pViewWindow**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The map view to which the commands are listening.

### Return Value

***DataType***: Boolean\
***Description:***

### Remarks
