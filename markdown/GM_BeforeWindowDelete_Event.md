# BeforeWindowDelete Event

### Description

The **BeforeWindowDelete** event notifies listeners that either a
**MapWindow** or a **DataWindow** is preparing to delete.

### Syntax

object\_**BeforeWindowDelete(*caption, cancel*)**

### Elements

**object**

Required. The **Application** object.

**caption**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The caption of the window to be deleted.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks

This event is fired when the *CChildFrame* receives the *OnClose*
message. This happens when the user presses the "X" button in the upper
right corner of the window or a close action occurs through automation.
