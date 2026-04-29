# AfterConnect Event

### Description

The **AfterConnect** event notifies listeners that the **Connection**
object has opened.

### Syntax

object\_**AfterConnect(*canceled*)**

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

An **AfterConnect** event is called for each **BeforeConnect**,
regardless of whether the operation was canceled.
