# BeforeDisconnect Event

### Description

The **BeforeDisconnect** event notifies listeners that the
**Connection** object is preparing to close.

### Syntax

object\_**BeforeDisconnect(*cancel*)**

### Elements

**object**

Required. The **Connection** object.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks
