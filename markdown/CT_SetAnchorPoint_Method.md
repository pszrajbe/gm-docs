# SetAnchorPoint Method

### Description

The **SetAnchorPoint** method sets the anchor point, which is the first
of the two points used for distance-and-azimuth and distance-and-bearing
calculation and display. This is typically used in the context of snap
operations, where the mouse click (which normally sets the anchor point)
has in effect been updated by the snap operation.

### Syntax

object.**SetAnchorPoint(*WorldX, WorldY, WorldZ*)**

### Elements

**object**

Required. The **GMPrecisionCoordinate** object.

**WorldX**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description***: Active Map View\'s world X coordinate.

**WorldY**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description***: Active Map View\'s world Y coordinate.

**WorldZ**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description***: Active Map View\'s world Z coordinate.

### Remarks

The anchor point may be set either programmatically using the
**SetAnchorPoint** method or interactively by the event control on a
mouse click event.
