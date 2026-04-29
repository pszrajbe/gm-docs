# AfterRemove Event

### Description

The **AfterRemove** event notifies listeners that the
**LibraryConnection** object has been removed.

### Syntax

object\_**AfterRemove(*pLibConnection, canceled*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**pLibConnection**

***I/O***: Input ***R/O***: Required ***DataType***: LibraryConnection
\*\
***Description***: A pointer to the **LibraryConnection** object. This
value is only populated if the operation was canceled. Otherwise, it is
Null.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates that the operation was terminated, so any
unprocessed items need to be cleaned up.

### Remarks

An **AfterRemove** method is called for each **BeforeRemove**,
regardless of whether or not the operation was canceled.
