# WorldToWindow Method

### Description

The **WorldToWindow** method converts *X*, *Y*, and *Z* world
coordinates to the Map View\'s *X* and *Y* window coordinates.

### Syntax

object.**WorldToWindow(*worldX, worldY, worldZ, windowX, windowY*)**

### Elements

**object**

Required. The **GMMapview** object.

**worldX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* world coordinate to convert.

**worldY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* world coordinate to convert.

**worldZ**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* world coordinate to convert.

**windowX\<**/p\>

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The *X* window coordinate for the specified world
coordinates.

**windowY**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The *Y* window coordinate for the specified world
coordinates.

### Remarks
