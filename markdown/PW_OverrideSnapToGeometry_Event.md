# OverrideSnapToGeometry Event

### Description

The **OverrideSnapToGeometry** event is raised to give the calling
object the ability to override the \"SnapToGeometry\" behavior with its
own.

### Syntax

object\_**OverrideSnapToGeometry(*SnapItem, Cancel, Overridden,
SnapOperationResult*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**SnapItem**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:*** The current item to which to attempt snap.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s \"SnapToGeometry\" processing without
overriding it. The default value is False.

**Overridden**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set to True by the calling object to indicate that
the operation\'s \"SnapToGeometry\" behavior was overridden. If the
*Cancel* argument is True, this argument is ignored by the operation.
The default value is False.

**SnapOperationResult**

***I/O***: Output ***R/O***: Required ***DataType***: **SnapResult**\
***Description:*** If the *Overridden* argument is True, the
*SnapOperationResult* populated by the calling object should be used.

### Remarks
