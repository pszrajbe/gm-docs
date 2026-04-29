# Remove Method

### Description

The **Remove** method unregisters the command from the view listener.

### Syntax

object.**Remove(*pViewWindow, pCommand*)**

### Elements

**object**

Required. The **GMViewListeners** object.

**pViewWindow**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The current map window.

**pCommand**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The command to be removed.

### Remarks

After the entry has been removed from the view listeners list, the
next-highest priority command that is ignoring events at this view has
its **RestoreEvents** method called.
