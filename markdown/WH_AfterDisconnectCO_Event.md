# AfterDisconnect Event

### Description

The **AfterDisconnect** event notifies listeners that the **Connection**
object has closed.

### Syntax

object\_**AfterDisconnect(*canceled*)**

### Elements

**object**

Required. The **Connection** object.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that the operation was terminated, so it is
necessary to clean up any unprocessed items.

### Return Value

None

### Remarks

An **AfterDisconnect** event is called for each **BeforeDisconnect**,
regardless of whether the operation was canceled.
