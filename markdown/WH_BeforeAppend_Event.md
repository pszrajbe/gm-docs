# BeforeAppend Event

### Description

The **BeforeAppend** event notifies listeners that a **Connection**
object is about to be appended to the **Connections** collection object.

### Syntax

object\_**BeforeAppend(*pConnection, cancel*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A pointer to the **Connection** object to be
appended.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wants to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None
