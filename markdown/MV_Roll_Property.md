# Roll Property

### Description

The **Roll** property sets and returns the angle of a camera\'s looking
at a point. If the point is the center point of the view and the camera
is the eye point, the vector is the line between the center of the view
and the eye point. Roll is the rotation around this vector from the
camera's perspective in a clockwise (positive) direction.

### Syntax

object.**Roll**

### Elements

**object**

Required. The **GMMapView** object.

### DataType

Read-Write Double

### Remarks

A value of 0 denotes that the camera is upright. The value can range
from -90 to 90. The default value is 0 and is ignored in the 2D view.

![](mapview_roll.gif){border="0" vspace="0" hspace="0"}
