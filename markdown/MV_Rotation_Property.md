# Rotation Property

### Description

The **Rotation** property sets and returns a rotation angle. When no
tilt is provided, the rotation angle and roll angle are the same.
However, as tilt is applied, the rotation is around the vector that that
goes from the camera to the ground where the vector is perpendicular to
the ground. The rotation is in a clockwise (positive) direction.

### Syntax

object.**Rotation**

### Elements

**object**

Required. The **GMMapView** object.

### DataType

Read-Write Double

### Remarks

The value can go from -360 to 360 degrees. The default value is 0 which
denotes pointing North.

![](mapview_rotation.gif){border="0" vspace="0" hspace="0"}
