# BeforeWriteResult Event

### Description

The **BeforeWriteResult** event is raised to indicate that a split
feature operation has been performed but that the results have not been
written to the warehouse. Before firing this event, the bookmark of the
**Recordset** property is set to the last modified record, which is the
feature being created as a result of the split. This event is invoked in
a loop for each newly created feature.

### Syntax

object\_**BeforeWriteResult(*Cancel*)**

### Elements

**object**

Required. The **CustomSplitFeatureAdvisor** object.

**Cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Set by the controlling object to indicate whether or
not to cancel the resulting features of the split feature operation.

### Remarks
