# OverrideMapWindowPopUpMenu Event

### Description

The **OverrideMapWindowPopUpMenu** event notifies listeners that the map
window\'s right-click pop-up menu is preparing to be invoked, and
provides the opportunity to override the pop-up menu.

### Syntax

object\_**OverrideMapWindowPopUpMenu(*mapWindow, windowX, windowY,
cancel*)**

### Elements

**object**

Required. The **Application** object.

**mapWindow**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the **MapWindow** object that
received the **OnRButtonUp** event from the operating system.

**windowX**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The X coordinate of the window in which the
right-click occurred. Passed into **OnRButtonUp**.

**windowY**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The Y coordinate of the window in which the
right-click occurred. Passed into **OnRButtonUp**.

**cancel**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wants to
stop this operation (not display the default pop-up menu). A value of
False indicates that the event handler wants to continue this operation
(display the default pop-up menu). The default value is False.

### Return Value

None

### Remarks

If there are multiple event handlers and one of them sends back a value
of True for the *cancel* parameter, all subsequent event handlers are
not executed.
