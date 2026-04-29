# BeforeAppend Event

### Description

The **BeforeAppend** event notifies listeners that a
**LibraryConnection** object is about to be appended to the
**LibraryConnections** collection object.

### Syntax

object\_**BeforeAppend(*pLibConnection, cancel*)**

### Elements

**object**

Required. The **LibraryConnections** object.

**pLibConnection**

***I/O***: Input ***R/O***: Required ***DataType***: LibraryConnection
\*\
***Description***: A pointer to the **LibraryConnection** object to be
appended.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***: Indicates whether or not this operation should be
terminated. True indicates that the client component that is handling
this event wishes to stop this operation. False indicates continuing
with the operation.

### Remarks
