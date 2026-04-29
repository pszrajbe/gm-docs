# AfterWindowDelete Event

### Description

The **AfterWindowDelete** event notifies listeners that either a
**MapWindow** or a **DataWindow** has finished deleting.

### Syntax

object\_**AfterWindowDelete(*caption, canceled*)**

### Elements

**object**

Required. The **Application** object.

**caption**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The caption of the window that was deleted.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that the window deletion was terminated, so
any unprocessed items should be cleaned up.

### Return Value

None

### Remarks

An **AfterWindowDelete** event is called for each **BeforeWindowDelete**
event.
