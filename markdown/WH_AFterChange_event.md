# AfterChange Event

### Description

The **AfterChange** event notifies listeners that a property of the
**Connection** object has changed.

### Syntax

object\_**AfterChange(*pConnection, changeType, canceled*)**

### Elements

**object**

Required. The **Connections** object.

**pConnection**

***I/O***: Input ***R/O***: Required ***DataType***: object\
***Description***: A pointer to the changed **Connection** object.

**changeType**

***I/O***: Input ***R/O***: Required ***DataType***: Long Integer\
***Description***: The property that was changed - 1. Name, 2.
Description.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that operation was terminated, so it is
necessary to clean up any unprocessed items.

### Return Value

None

### Remarks

An **AfterChange** method is called for each **BeforeChange**,
regardless of whether the operation was canceled.
