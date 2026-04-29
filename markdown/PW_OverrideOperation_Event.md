# OverrideOperation Event

### Description

The **OverrideOperation** event is raised to allow custom event handler
objects to override the entire Snap Operation\'s behavior.

### Syntax

object\_**OverrideOperation(*Cancel, Overridden, SnapOperationResult*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s default behavior. The default value is False.

**Overridden**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Indicates whether or not the snap processing was
overridden. The default value is False.

**SnapOperationResult**

***I/O***: Output ***R/O***: Required ***DataType***: **SnapResult**\
***Description:*** If the *Overridden* argument is True, the
*SnapOperationResult* populated by the event handler should be used.

### Remarks
