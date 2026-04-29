# GetRange Method

### Description

The **GetRange** method returns the range of the objects currently
displayed in the Map View window. The range is in world coordinates and
spans from the lower-left to the upper-right current Map View display.

### Syntax

object.**GetRange(*x1, y1, z1, x2, y2, z2*)**

### Elements

object

Required. The **GMMapview** object.

x1

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* world coordinate of the lower-left extent of
the Map View display.

y1

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* world coordinate of the lower-left extent of
the Map View display.

z1

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* world coordinate of the lower-left extent of
the Map View display.

x2

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* world coordinate of the upper-right extent of
the Map View display.

y2

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* world coordinate of the upper-right extent of
the Map View display.

z2

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* world coordinate of the upper-right extent of
the Map View display.

### Remarks

Resizing the window or recentering, panning, or zooming the objects in
the window changes the range values.
