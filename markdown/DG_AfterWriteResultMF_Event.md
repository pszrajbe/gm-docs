# AfterWriteResult Event

### Description

The **AfterWriteResult** event is raised to indicate that the result of
merging the features has been written to the warehouse.

### Syntax

object\_**AfterWriteResult(*Canceled*)**

### Elements

**object**

Required. The **CustomMergeFeaturesAdvisor** object.

**Canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not the merge processing was
canceled. The default value is False. If this argument is False, the
bookmark of the first member of the **Recordsets** property will be set
to the newly created feature record. Otherwise, the bookmark of the
first member of the **Recordsets** property will point to the first
feature that has been selected for merging.
