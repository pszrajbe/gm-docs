# BeforeCheckBestSnapResult Event

### Description

The **BeforeCheckBestSnapResult** event is raised before the check to
determine if the snap point should be kept.

### Syntax

object\_**BeforeCheckBestSnapResult(*SnapOperationResult, Cancel*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**SnapOperationResult**

***I/O:*** Input ***R/O:*** Required ***DataType:*** **SnapResult**\
***Description:*** The results computed by the Snap Operation.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** This argument is set by the event handler to indicate
whether or not to cancel the operation\'s \"CheckBestSnapResult\"
processing. The default value is False.

### Remarks
