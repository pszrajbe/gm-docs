# BeforeConnect Event

### Description

The **BeforeConnect** event notifies listeners that the
**LibraryConnection** object is preparing to open.

### Syntax

object\_**BeforeConnect(*cancel*)**

### Elements

**object**

Required. The **LibraryConnection** object.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates whether or not this operation should be
terminated. True indicates that the client component that is handling
this event wants to stop this operation. False indicates continuing with
the operation.

### Remarks
