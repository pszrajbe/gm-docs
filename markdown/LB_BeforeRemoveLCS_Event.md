# BeforeRemove Event

### Description

The **BeforeRemove** event notifies listeners that the specified
**LibraryConnection** object is about to be removed from the collection.

### Syntax

object\_**BeforeRemove(*pLibConnection, cancel*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**pLibConnection**

***I/O***: Input ***R/O***: Required ***DataType***: LibraryConnection
\*\
***Description***: A pointer to the **LibraryConnection** object to be
deleted.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates whether or not this operation should be
terminated. True indicates that the client component that is handling
this event wants to stop this operation. False indicates continuing with
the operation.

### Remarks
