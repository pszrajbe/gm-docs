# OverrideCheckBestSnapResult Event

### Description

The **OverrideCheckBestSnapResult** event is raised to allow the calling
object to override the \"CheckBestSnapResult\" behavior with its own.

### Syntax

object\_**OverrideCheckBestSnapResult(*SnapOperationResult, Cancel,
Overridden, BestSnapOperationResult*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**SnapOperationResult**

***I/O:*** Input ***R/O:*** Required ***DataType:*** **SnapResult**\
***Description:*** The results computed by the Snap Operation.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s \"CheckBestSnapResult\" processing without
overriding it. The default value is False.

**Overridden**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
the operation\'s \"CheckBestSnapResult\" processing was overridden. If
the *Cancel* argument is True, this argument is ignored by the
operation. The default value is False.

**BestSnapOperationResult**

***I/O***: Output ***R/O***: Required ***DataType***: **SnapResult**\
***Description:*** If *Overridden* is True, the
*BestSnapOperationResult* argument populated by the event handler should
be used. This argument represents the current best snap result as
defined by the calling object for all objects previously processed
during the invocation of the operation.

### Remarks
