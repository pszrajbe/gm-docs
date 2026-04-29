# AfterAppend Event

### Description

The **AfterAppend** event notifies listeners that a **Connection**
object has been appended to the collection.

### Syntax

object\_**AfterAppend(*pConnection, canceled*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: A pointer to the **Connection** object just appended.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that the operation was terminated, so it is
necessary to clean up any unprocessed items.

### Return Value

None

### Remarks

An **AfterAppend** method is called for each **BeforeAppend**,
regardless of whether or not the operation was canceled.
