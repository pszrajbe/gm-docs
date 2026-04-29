# DeleteVertex Method

### Description

The **DeleteVertex** method removes a vertex from the geometry. The
vertex to delete is specified by its index within the geometry.

### Syntax

object.**DeleteVertex(*Item, vertex*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:***\
***Description:*** A specific geometry object in the
**GeometryEditService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

**vertex**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The index of the vertex (within the geometry) to
delete.

### Remarks

The **DeleteVertex** method fails if an invalid geometry would result
from the deletion. Therefore, the **IsEditable** method is recommended
as a means of testing if a deletion is valid before calling
**DeleteVertex** method.
