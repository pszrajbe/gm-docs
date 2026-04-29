# DisplayWorldPoint Method

### Description

The**DisplayWorldPoint** method displays a Map View's world point in the
control's coordinate display field. The method converts the world point
to the active coordinate type and formats the value for display.

### Syntax

object.**DisplayWorldPoint(*WorldX, WorldY, WorldZ*)**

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

If the active coordinate type is one of the relative types, the given
point is considered as the second of two points, with the first point
being the last point given to the control. This last given point is
called the *anchor point*. The anchor point may be set either
programmatically using the **SetAnchorPoint** method or interactively by
the event control on a mouse click event.
