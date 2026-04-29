# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate the start of the
process of associating the source feature to the feature(s) to
associate.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomAssociateAdvisor** object

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** Set by the event handler to indicate whether or not
to cancel the operation altogether.

### Remarks
