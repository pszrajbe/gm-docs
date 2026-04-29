# BeforeRemove Event

### Description

The **BeforeRemove** event notifies listeners that the **Connection**
object at the specified index is about to be removed from the
collection.

### Syntax

object\_**BeforeRemove(*pConnection, cancel*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A pointer to the **Connection** object to be removed.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks
