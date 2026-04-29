# BeforeExtentChange Event

### Description

The **BeforeExtentChange** event notifies listeners that the extent of
the **GMMapview** is about to change.

### Syntax

object\_**BeforeExtentChange(*extentConstants, x1, y1, z1, x2, y2, z2,
cancel*)**

### Elements

**object**

Required. The **GMMapview** object

**extentConstants**

***I/O:*** Input ***R/O:*** Required ***DataType:***
*ExtentChangeConstants*\
***Description:***An enumerated type an enumerated type that specifies
which **GMMapview** operation is about to change the view extent:

- gmmvFit = 1
- gmmvZoomArea = 2
- gmmvZoom = 3
- gmmvPan = 4
- gmmvCenter = 5
- gmmvRotate = 6
- gmmvPreviousView = 7
- gmmvFitSelectedObjects = 8
- gmmvCenterSelectedObjects = 9
- gmmvFitSelectedLegendEntries = 10
- gmmvSetDisplayScale = 11

**x1**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The X world coordinate of the lower-left extent of
the Map View display.

**y1**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Y world coordinate of the lower-left extent of
the Map View display.

**z1**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Z world coordinate of the lower-left extent of
the Map View display.

**x2**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The X world coordinate of the upper-right extent of
the Map View display.

**y2**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Y world coordinate of the upper-right extent of
the Map View display.

**z2**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The Z world coordinate of the upper-right extent of
the Map View display.

**cancel**

***I/O:*** Input/Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates whether or not this operation should be
terminated. A value of True indicates the event handler wishes to stop
this operation. A value of False indicates continuing with the
operation.
