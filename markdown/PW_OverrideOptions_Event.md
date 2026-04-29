# OverrideOptions Event

### Description

The **OverrideOptions** event is raised to specify the processing
options that are used by the operation to determine its snap behavior
and to give the event handler the ability to override those processing
options.

### Syntax

object\_**OverrideOptions(*SnapOptions*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**SnapOptions**

***I/O***: Output ***R/O***: Required ***DataType***: **SnapOptions**\
***Description:*** This argument contains the processing options used by
the operation. The event handler overrides these options to change the
behavior of the Snap Operation.

### Remarks
