# AfterWriteResult Event

### Description

The **AfterWriteResult** event is raised to indicate whether or not the
results of the split feature operation have been written to the
warehouse. This event is invoked in a loop for each feature that is
split.

### Syntax

object\_**AfterWriteResult(*Canceled*)**

### Elements

**object**

Required. The **CustomSplitFeatureAdvisor** object.

**Canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the results of the split
feature operation were canceled. If this argument is False, the bookmark
of the **Recordset** property will be set to the newly created feature
record. Otherwise, the bookmark of the **Recordset** property will point
to the feature that has been selected for splitting.

### Remarks
