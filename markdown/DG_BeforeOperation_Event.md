# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate that the process
that edits a feature\'s geometry is about to begin.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomEditGeometryAdvisor** object.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: This parameter is set by the event handler to
indicate whether or not to cancel the operation\'s default edit
behavior. The default value is False.
