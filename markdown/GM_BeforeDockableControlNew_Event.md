# BeforeDockableControlNew Event

### Description

The **BeforeDockableControlNew** event notifies listeners that a new
DockableControl is preparing to be constructed.

### Syntax

object\_**BeforeDockableControlNew(*progID, cancel*)**

### Elements

**object**

Required. The **Application** object.

**progID**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The programmatic identifier for the DockableControl
to be created.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks
