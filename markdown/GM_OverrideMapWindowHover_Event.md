# OverrideMapWindowHover Event

### Description

The **OverrideMapWindowHover** event notifies listeners that the cursor
is hovering over a located feature, and that a tooltip and a PickQuick
indicator are preparing to display.

### Syntax

object\_**OverrideMapWindowHover(*mapWindow, locatedObjectsCollection,
worldX, worldY, worldZ, cancel*)**

### Elements

**object**

Required. The **Application** object.

**mapWindow**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the **MapWindow** object

**locatedObjectsCollection**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the
**LocatedObjectsCollection** that contains the feature that is being
located

**worldX**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: The world X coordinate of the cursor

**worldY**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: The world Y coordinate of the cursor

**worldZ**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***: The world Z coordinate of the cursor

**cancel**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler is stopping
this operation (not displaying the default tooltip and PickQuick GUIs).
A value of False indicates that the event handler is continuing this
operation (displaying the default tooltip and PickQuick GUIs). The
default value is False.

### Return Value

None

### Remarks

If there are multiple event handlers and one of them sends back a value
of True for the *cancel* parameter, all subsequent event handlers are
not executed.
