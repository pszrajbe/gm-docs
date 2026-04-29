# BroadcastWorldPoint Method

### Description

The **BroadcastWorldPoint** method generates standard mouse events from
precision world coordinates. The purpose of this function is to preserve
the precision of the world coordinates by not continuously converting
between world and window units. The **GMMapview** object receives the
world coordinates of the specified point, converts them to window
coordinates, and passes both sets of coordinates (window and world) to
the Event Server. This event eventually gets fired by the Event Control
and the command receives it.

### Syntax

object.**BroadcastWorldPoint(*nMsg, nMetaKeyFlag, worldX, worldY,
worldZ, bMoveCursor*)**

### Elements

**object**

Required. The **GMMapView** object.

**nMsg**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description***: The standard window button event.

[![](list.gif){border="0" width="12"
height="11"}](MV_untitled00000044.htm) Select to display values for this
argument.

**nMetaKeyFlag**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description***: Indicates whether various virtual keys are down. This
parameter can be any combination of the following values:

MK_CONTROL Set if the CTRL key is down MK_LBUTTON Set if the left mouse
button is down. MK_MBUTTON Set if the middle mouse button is down
MK_RBUTTON Set if the right mouse button is down. MK_SHIFT Set if the
SHIFT key is down. gmecPrecise Set if this point is a precision keyin

**worldX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description***: X coordinate of the precision point in world units.

worldY

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description***: Y coordinate of the precision point in world units.

**worldZ**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description***: Z coordinate of the precision point in world units.

**bMoveCursor**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description***: Indicates whether to move the cursor to the specified
point. If the specified point is outside of the window extent, the
cursor movement is not to be performed. If this argument is omitted, it
defaults to **False**.

### Return Value

***DataType***: Long

### Remarks
