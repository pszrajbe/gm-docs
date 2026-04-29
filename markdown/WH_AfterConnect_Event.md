# AfterConnect Event

### Description

The **AfterConnect** event notifies listeners that a **Connection**
object has opened.

### Syntax

object\_**AfterConnect(*pConnection, canceled*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: object\
***Description***: A pointer to the **Connection** object opened.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that operation was terminated, so it is
necessary to clean up any unprocessed items.

### Return Value

None

### Remarks

An **AfterConnect** method is called for each **BeforeConnect**,
regardless of whether the operation was canceled.
