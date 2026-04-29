# AfterAppend Event

### Description

The **AfterAppend** event notifies listeners that a
**LibraryConnection** object has been appended to the collection.

### Syntax

object\_**AfterAppend(*pLibConnection, canceled*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**pLibConnection**

***I/O***: Input ***R/O***: Required ***DataType***: LibraryConnection
\*\
***Description***: A pointer to the **LibraryConnection** object just
added.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates that operation was terminated, so any
unprocessed items need to be cleaned up.

### Remarks

An **AfterAppend** method is called for each **BeforeAppend**,
regardless of whether or not the operation was canceled.
