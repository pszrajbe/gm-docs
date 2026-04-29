# SetMousePointer Method

### Description

The **SetMousePointer** method specifies the cursor type (cross hairs,
NW arrow, and so forth) in which to set the mouse pointer. Optionally, a
selection/locate tolerance can be assigned to the mouse pointer.

### Syntax

object.**SetMousePointer(*CursorID, LocateTolerance*)**

### Elements

**object**

Required. The **Application** object.

**CursorID**

***I/O***: Input ***R/O:*** Required ***DataType:*** CursorType Constant
(Long)\
***Description:*** The cursor type to assign to the mouse pointer.

[![](list.gif){border="0" width="12"
height="11"}](GM_untitled00000211.htm) Select to display values for this
argument.

**LocateTolerance**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Long\
***Description:*** The locate tolerance (in pixels) to use in selecting
items with the mouse.

### Remarks
