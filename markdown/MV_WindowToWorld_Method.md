# WindowToWorld Method

### Description

The **WindowToWorld** method converts *X* and *Y* window coordinates to
their corresponding *X*, *Y*, and *Z* world coordinates. The world
coordinate values depend on the units of resolution for the Map View\'s
coordinate system.

### Syntax

object.**WindowToWorld(*windowX, windowY, worldX, worldY, worldZ*)**

### Elements

**object**

Required. The **GMMapview** object.

**windowX**/p\>

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The *X* window coordinate to convert.

**windowY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The *Y* window coordinate to convert.

**worldX**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* world coordinate for the specified window
coordinates.

**worldY**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* world coordinate for the specified window
coordinates.

**worldZ**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* world coordinate for the specified window
coordinates.

### Remarks
