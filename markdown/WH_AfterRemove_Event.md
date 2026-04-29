# AfterRemove Event

### Description

The **AfterRemove** event notifies listeners that the **Connection**
object has been removed.

### Syntax

object\_**AfterRemove(*pConnection, canceled*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A pointer to the **Connection** object. This value is
**[only]{.underline}** populated if the operation was canceled.
Otherwise, it is Null.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that the operation was terminated, so it is
necessary to clean up any unprocessed items.

### Return Value

None

### Remarks

An **AfterRemove** method is called for each **BeforeRemove**,
regardless of whether or not the operation was canceled.
