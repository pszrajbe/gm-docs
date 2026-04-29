# AfterConnect Event

### Description

The **AfterConnect** event notifies listeners that a
**LibraryConnection** object has opened.

### Syntax

object\_**AfterConnect(*pLibConnection, canceled*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**pLibConnection**

***I/O***: Input ***R/O***: Required ***DataType***: LibraryConnection
\*\
***Description***: A pointer to the **LibraryConnection** object that is
being opened.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates that operation was terminated, so any
unprocessed items need to be cleaned up.

### Remarks

An **AfterConnect** method is called for each **BeforeConnect**,
regardless of whether or not the operation was canceled.
