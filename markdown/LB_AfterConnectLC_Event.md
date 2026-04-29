# AfterConnect Event

### Description

The **AfterConnect** event notifies listeners that the
**LibraryConnection** object has opened.

### Syntax

object\_**AfterConnect(*canceled*)**

### Elements

**object**

Required. The **LibraryConnection** object.

**canceled**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates that the operation was terminated, so any
unprocessed items need to be cleaned up.

### Remarks

An **AfterConnect** method is called for each **BeforeConnect**,
regardless of whether or not the operation was canceled.
