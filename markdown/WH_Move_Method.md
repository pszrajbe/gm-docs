# Move Method

### Description

The **Move** method dynamically displays the position of a geometry that
is being moved. The **Move** method requires a **Point** object as
input. This point serves as a temporary stop point for the move. As the
location of this point changes, the geometry is repositioned.

Unlike the **EndMove** method, the **Move** method does not complete the
move. Therefore, the **CancelMove** method can be called to terminate
the move and retain the original position of the geometry.

### Syntax

object.**Move(*point*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The temporary end point for the move.

### Remarks

The **Move** method must be called after the **BeginMove** method and
before the **EndMove** method. Otherwise, an error results.
