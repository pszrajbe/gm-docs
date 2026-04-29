# AfterCheckBestSnapResult Event

### Description

The **AfterCheckBestSnapResult** event is raised after the check to
determine whether to keep the current snap information or the best snap
information as defined by the event handler.

### Syntax

object\_**AfterCheckBestSnapResult(*Canceled,
BestSnapOperationResult*)**

### Elements

**object**

Required. The **CustomSnapAdvisor** object

**Canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not the process that performs
the \"CheckBestSnapResult\" was canceled. The default value is False.

**BestSnapOperationResult**

***I/O:*** Output ***R/O:*** Required ***DataType:*** **SnapResult**\
***Description:*** If the *Canceled* argument is False, this argument
indicates whether or not it contains the best snap operation result.

### Remarks
