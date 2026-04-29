# AfterDisconnect Event

### Description

The **AfterDisconnect** event notifies listeners that a
**LibraryConnection** object has closed.

### Syntax

object\_**AfterDisconnect(*pLibConnection, canceled*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**pLibConnection**

***I/O***: Input ***R/O***: Required ***DataType***: LibraryConnection
\*\
***Description***: A pointer to the **LibraryConnection** object that is
being closed.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates that operation was terminated, so any
unprocessed items need to be cleaned up.

### Remarks

An **AfterDisconnect** method is called for each **BeforeDisconnect**,
regardless of whether or not the operation was canceled.
