# BeforeWindowNew Event

### Description

The **BeforeWindowNew** event notifies listeners that either a
**MapWindow** or a **DataWindow** is preparing to be created.

### Syntax

object\_**BeforeWindowNew(*vbCancel*)**

### Elements

**object**

Required. The **Application** object.

**vbCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks

This event is fired when the *CMDIChildWnd* creates the new frame. This
happens when the user invokes the New Map/Data Window command, or a
NewMapWindow/NewDataWindow method is called on the **Document**
programmatically.

If any of the **BeforeWindowNew** events return a vbCancel as true, then
no window is created and subsequent **BeforeWindowNew** events are not
called.
