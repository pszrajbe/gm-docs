# PreserveMapScaleWhenResizing Property

### Description

The **PreserveMapScaleWhenResizing** property specifies whether to
preserve the map scale when resizing the Map Window. If **True**, then
resizing the Map Window does not change map scale. Instead, it only
increases or decreases the amount of data seen on the window. If this
value is **False**, then resizing the window executes a fit operation.
As a result, the original window is fitted onto the new window.

### Syntax

object.**PreserveMapScaleWhenResizing**

### Elements

**object**

Required. The **GMMapView** object.

### DataType

Read-Write Boolean

### Remarks
