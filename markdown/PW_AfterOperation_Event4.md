# AfterOperation Event

### Description

The **AfterOperation** event is raised to indicate whether or not the
process of updating the snapped feature at the snap point was performed.
If the process was performed, it does not necessarily mean that the
snapped feature was updated.

### Syntax

object\_**AfterOperation(*Canceled*)**

### Elements

**object**

Required. The **CustomUpdateSnappedFeatureAdvsr** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the process of updating the
snapped feature at the snap point was canceled.

### Remarks
