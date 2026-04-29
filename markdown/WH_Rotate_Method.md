# Rotate Method

### Description

The **Rotate** method dynamically displays the position of a geometry
that is being rotated. The **Rotate** method requires a **Point** object
as input. This point serves as a temporary stop point for the rotation.
As the location of this point changes, the geometry is repositioned.

Unlike the **EndRotate** method, the **Rotate** method does not complete
the rotation. Therefore, the **CancelRotate** method can be called to
terminate the rotation and retain the original position of the geometry.

### Syntax

object.**Rotate(*point*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The temporary end point for the rotate.

### Remarks

The **Rotate** method must be called after the **BeginRotate** method
and before the **EndRotate** method. Otherwise, an error results.
