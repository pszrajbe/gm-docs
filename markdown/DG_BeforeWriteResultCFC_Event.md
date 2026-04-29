# BeforeWriteResult Event

### Description

The **BeforeWriteResult** event is raised to indicate that the process
of changing the underlying store of a feature has been performed, but
the result has not been written to the warehouse.

### Syntax

object\_**BeforeWriteResult(*Cancel*)**

### Elements

**object**

Required. The **CustomChangeFeatureClassAdvisor** object.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Set by the event handler object to indicate whether
or not to cancel the change feature class result. The default value is
False.

### Remarks
