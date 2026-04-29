# ClipMousePointer Method

### Description

The **ClipMousePointer** method restricts the mouse pointer to the Map
Window area or releases a restricted mouse pointer from the Map Window
area. This method accepts a Boolean argument to specify whether to
restrict or release the mouse pointer.

### Syntax

object.**ClipMousePointer(*clip_restore*)**

### Elements

**object**

Required. The **MapWindow** object.

**clip_restore**

***I/O***: Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Restricts the mouse pointer to the Map Window area or
releases the mouse pointer from the Map Window area. If this argument is
**True**, the mouse pointer is restricted to the workspace area. If this
argument is **False**, the mouse pointer is not restricted to the
workspace area.

### Remarks
