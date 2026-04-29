# BeforeBreak Event

### Description

The **BeforeBreak** event is raised to indicate that the process that
breaks the snapped feature at the snap point is about to begin.

### Syntax

object\_**BeforeBreak(*Cancel*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s breaking of the snapped feature. The default
value is False.

### Remarks
