# AfterExtentChange Event

### Description

The **AfterExtentChange** event notifies listeners that the extent of
the **GMMapview** has changed.

### Syntax

object\_**AfterExtentChange(*extentConstants, x1, y1, z1, x2, y2, z2,
canceled*)**

### Elements

**object**

Required. The **GMMapview** object

**extentConstants**

***I/O:*** Input ***R/O:*** Required ***DataType:***
*ExtentChangeConstants*\
***Description:***An enumerated type that specifies which **GMMapview**
operation has changed the view extent:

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

**canceled**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates that the Extent Change was terminated, so
it is necessary to clean up any unprocessed items.
