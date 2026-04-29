# ZoomArea Method

### Description

The **ZoomArea** method fills the Map View window with the portion of
the display contained within a specified rectangular area. The
rectangular area is defined by specifying its lower-left and upper-right
corners (in world coordinates). The objects in the Map View resize
(proportionally) to fill the window.

### Syntax

object.**ZoomArea(*x1, y1, z1, x2, y2, z2*)**

### Elements

object

Required. The **GMMapview** object.

**x1\<**/p\>

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* coordinate for the lower-left corner of the
rectangular area in which to zoom.

**y1**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* coordinate for the lower-left corner of the
rectangular area in which to zoom.

**z1**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* coordinate for the lower-left corner of the
rectangular area in which to zoom.

**x2**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* coordinate for the upper-right corner of the
rectangular area in which to zoom.

**y2**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* coordinate for the upper-right corner of the
rectangular area in which to zoom.

**z2**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* coordinate for the upper-right corner of the
rectangular area in which to zoom.

### Remarks

This method does not automatically repaint the Map View screen.
