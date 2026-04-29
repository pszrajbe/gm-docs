# AfterDisconnect Event

### Description

The **AfterDisconnect** notifies listeners that a **Connection** object
has closed.

### Syntax

object\_**AfterDisconnect(*pConnection, canceled*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A pointer to the **Connection** object that has
closed.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that the operation was terminated, so it is
necessary to clean up any unprocessed items.

### Return Value

None

### Remarks

An **AfterDisconnect** method is called for each **BeforeDisconnect**,
regardless of whether the operation was canceled.
