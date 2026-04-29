# BeforeWriteResult Event

### Description

The **BeforeWriteResult** event is raised to indicate that the process
of merging the features has been performed but that the result has not
been written to the warehouse. Before firing this event, the bookmark of
the first member of the **Recordsets** property will be set to the last
modified record, which is the feature being created as a result of the
merge.

### Syntax

object\_**BeforeWriteResult(*Cancel*)**

### Elements

**object**

Required. The **CustomMergeFeaturesAdvisor** object.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Set by the controlling object to indicate whether or
not to cancel the merge result. The default value is False.
