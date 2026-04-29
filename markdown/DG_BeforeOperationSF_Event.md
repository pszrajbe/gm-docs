# BeforeOperation Event

### Description

The **BeforeOperation** event is raised to indicate that the process
that splits the feature is about to begin.

### Syntax

object\_**BeforeOperation(*Cancel*)**

### Elements

**object**

Required. The **CustomSplitFeatureAdvisor** object.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Set by the controlling object to indicate whether or
not to cancel the operation\'s default splitting behavior. The default
value is False.

### Remarks
