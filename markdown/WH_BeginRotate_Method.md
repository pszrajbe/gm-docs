# BeginRotate Method

### Description

The **BeginRotate** method initiates the rotate geometry action.
Rotation is not complete until the **EndRotate** method is used.

The **BeginRotate** method requires two **Point** objects as input. One
point (the origin point) is a stationary point. The geometry rotates
around this point. The other point is a starting a reference point. The
end point of the rotation is supplied through the **EndRotate** method.

### Syntax

object.**BeginRotate(*point, origin*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The starting reference point for the rotation.

**origin**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The stationary point (origin point) about which to
rotate the geometry.

### Remarks

The **Rotate** method can be called to show the dynamics of the
rotation. Typically, this method is used in a **MouseMove** event.
