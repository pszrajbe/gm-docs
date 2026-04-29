# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate that the process
that updates the snapped feature at the snap point is about to begin.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation\'s updating of the snapped feature. The default
value is False.

### Remarks
