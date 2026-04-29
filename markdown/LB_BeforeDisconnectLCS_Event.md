# BeforeDisconnect Event

### Description

The **BeforeDisconnect** event notifies listeners that a
**LibraryConnection** object is preparing to close.

### Syntax

object\_**BeforeDisconnect(*pLibConnection, cancel*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**pLibConnection**

***I/O***: Input ***R/O***: Required ***DataType***: LibraryConnection
\*\
***Description***: A pointer to the **LibraryConnection** object that is
being closed.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates whether or not this operation should be
terminated. True indicates that the client component that is handling
this event wants to stop this operation. False indicates continuing with
the operation.

### Remarks
