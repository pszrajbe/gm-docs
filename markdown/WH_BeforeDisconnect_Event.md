# BeforeDisconnect Event

### Description

The **BeforeDisconnect** event notifies listeners that a **Connection**
object is preparing to close.

### Syntax

object\_**BeforeDisconnect(*pConnection, cancel*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A pointer to the **Connection** object being closed.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks
