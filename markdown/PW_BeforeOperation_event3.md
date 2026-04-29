# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate that the process
that snaps the **InputPoint** to the **InputObjects** is about to begin.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s default snapping behavior. The default value
is False.

### Remarks
