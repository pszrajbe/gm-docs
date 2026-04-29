# BeforeDisconnect Event

### Description

The **BeforeDisconnect** event notifies listeners that the
**LibraryConnection** object is preparing to close.

### Syntax

object\_**BeforeDisconnect(*cancel*)**

### Elements

**object**

Required. The **LibraryConnection** object.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates whether or not this operation should be
terminated. True indicates that the client component handling this event
wishes to stop this operation. False indicates continuing with the
operation.
