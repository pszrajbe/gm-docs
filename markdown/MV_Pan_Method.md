# Pan Method

### Description

The **Pan** method shifts the display in the Map View window by a
specified amount (specified in world coordinates). The shift can be in
the *X*, *Y*, or both, directions. The *Z* direction is ignored.

### Syntax

object.**Pan(*deltaX, deltaY, deltaZ*)**

### Elements

**object**

Required. The **GMMapview** object.

**deltaX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The amount (in world coordinates) in which to shift
the view in the X direction.

**deltaY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The amount (in world coordinates) in which to shift
the view in the *Y* direction.

**deltaZ**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The amount (in world coordinates) in which to shift
the view in the *Z* direction.

### Remarks

This method does not automatically repaint the Map View screen.
