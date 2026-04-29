# AfterDisconnect Event

### Description

The **AfterDisconnect** event notifies listeners that the
**LibraryConnection** object has closed.

### Syntax

object\_**AfterDisconnect(*canceled*)**

### Elements

**object**

Required. The **LibraryConnection** object.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates that the operation was terminated, so any
unprocessed items need to be cleaned up.

### Remarks

An **AfterDisconnect** method is called for each **BeforeDisconnect**,
regardless of whether or not the operation was canceled.
