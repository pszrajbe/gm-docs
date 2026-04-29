# AfterOperation Event

### Description

The **AfterOperation** event is raised to indicate that the process of
snapping the **InputPoint** to the **InputObjects** has ended. It does
not necessarily mean that the **InputPoint** was snapped.

### Syntax

object\_**AfterOperation(*Canceled, SnapOperationResult*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the snap processing was
canceled. The default value is False.

**SnapOperationResult**

***I/O:*** Output ***R/O:*** Required ***DataType:*** **SnapResult**\
***Description:***

### Remarks
