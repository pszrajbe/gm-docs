# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate that the process
that merges features is about to begin.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomMergeFeaturesAdvisor** object.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Set by the controlling object to indicate whether or
not to cancel the operation\'s default merge behavior. The default value
is False.
