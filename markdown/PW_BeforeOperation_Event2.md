# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate the start of the
process of disassociating the target feature(s) from the source feature.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomDisassociateAdvisor** object

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** This argument is set by the event handler to indicate
whether or not to cancel the operation altogether.

### Remarks
