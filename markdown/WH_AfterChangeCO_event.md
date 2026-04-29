# AfterChange Event

### Description

The **AfterChange** event notifies listeners that a property of the
**Connection** object has been changed.

### Syntax

object\_**AfterChange(*changeType, canceled*)**

### Elements

**object**

Required. The **Connection** object.

**changeType**

***I/O***: Input ***R/O***: Required ***DataType***: Long Integer\
***Description***: The property that was changed - 1. Name, 2.
Description.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that the operation was terminated, so it is
necessary to clean up any unprocessed items.

### Return Value

None

### Remarks

An **AfterChange** event is called for each **BeforeChange**, regardless
of whether the operation was canceled.
