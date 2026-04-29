# CanActivate Method

### Description

The **CanActivate** method is called for every conflicting command
server at this view that is of equal or greater priority. This method is
only called for those Map View listener commands that specified custom
listener requirements for sharing access to the Map View. It returns
True or False.

### Syntax

object.**CanActivate(*CommandType, ListenerMask*)**

### Elements

**object**

Required. The **GMViewListeners** object.

**CommandType**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The type of command (selection, placement, edit, view
change, define subview, or tracker). Enumeration values are:
*NotAMapViewListener, TrackerCommand, SelectionCommand,
PlacementCommand, EditCommand, ViewChangeCommand*, or
*DefineSubviewCommand*.

**ListenerMask**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The mask of map view listener requirements for the
command.

### Return Value

***DataType***: Boolean\
***Description:*** If the command does not have custom requirements,
True is returned.

### Remarks
