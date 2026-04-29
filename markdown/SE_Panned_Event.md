# Panned Event

### Description

The **Panned** event is raised whenever a pan occurs in response to a
call to the **AutoPan** method. This event returns a pointer to the Map
View in which the pan occurred and to the X and Y coordinate positions
(in window units) of the cursor (after the pan).

### Syntax

object.**Panned(*MapView, WindowX, WindowY*)**

### Elements

**object**

Required. The **AutoPanService** object.

**MapView**

***I/O***: Output ***R/O:*** Required ***DataType:*** Variant\
***Description***: Returns the **GMMapview** object for the Map View
that was panned.

**WindowX**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: The X coordinate (in window units) of the cursor
after the pan.

**WindowY**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: The Y coordinate (in window units) of the cursor
after the pan.

### Remarks
