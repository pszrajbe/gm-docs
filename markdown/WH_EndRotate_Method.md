# EndRotate Method

### Description

The **EndRotate** method completes the rotate geometry action. This
method requires a **Point** object as input. This point serves as the
stop point of the rotation.

As a result of the **EndRotation** method, the geometry is rotated at a
distance and direction that is determined by the start point (specified
in the **BeginRotate** method) and the stop point. The rotation is
around the origin point (also specified in the **BeginRotate** method).

### Syntax

object.**EndRotate(*point*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The stop point (\"to point\") for the rotation.

### Remarks
