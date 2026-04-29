# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate that the process
that changes the underlying store for a feature is about to begin.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomChangeFeatureClassAdvisor** object.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Set by the event handler object to indicate whether
or not to cancel the operation\'s default change feature class behavior.
The default value is False.

### Remarks
