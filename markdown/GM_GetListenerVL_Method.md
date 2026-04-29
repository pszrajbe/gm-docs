# GetListener Method

### Description

The **GetListener** method returns the specified view listener entry. If
the command has custom listener requirements, this method is called for
each running view listener. This method returns the command object,
window object, command type (selection, tracker, and so forth), and
listener mask. Code can be inserted after the **GetListener** method is
called, to customize the view listening requirements.

### Syntax

object.**GetListener(*ListenerNum, pViewWindow, pCommand, pCommandType,
pListenerMask*)**

### Elements

**object**

Required. The **GMViewListeners** object.

**ListenerNum**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The specified view listener entry to be returned.

**pViewWindow**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***: The map view with which the command is to be
associated.

**pCommand**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***: The new map view listener command to be added.

**pCommandType**

***I/O***: Output ***R/O***: Required ***DataType***: Long\
***Description***: The type of command (selection, placement, edit, view
change, define subview, or tracker). Enumeration values are:
*NotAMapViewListener, TrackerCommand, SelectionCommand,
PlacementCommand, EditCommand, ViewChangeCommand*, or
*DefineSubviewCommand*.

**pListenerMask**

***I/O***: Output ***R/O***: Required ***DataType***: Long\
***Description***: The mask of map view listener requirements for the
command.

### Remarks

This method is typically used by commands that implement their own
**CanActivate** method.
