# InsertVertexBefore Method

### Description

The **InsertVertexBefore** method inserts a vertex into a geometry
object. The geometry object must be currently appended to the
**GeometryEditService** object. The vertex is inserted by adding a
**Point** object to the **Points** collection that is owned by the
geometry object.

The **InsertVertexBefore** method requires a **Point** object and the
appended geometry object (or its index within the collection) as inputs.
This method also requires the index of the vertex (within the geometry
object) in which the inserted vertex is to precede.

### Syntax

object.**InsertVertexBefore(*Item, vertex, point*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** A specific geometry object in the
**GeometryEditService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

**vertex**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The index of the vertex (within the geometry object)
for which the inserted vertex is to precede.

**point**

***I/O***: Input ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The **Point** object to insert.

### Remarks

Each **Point** object owned by the geometry object represents a vertex
in the geometry. However, the index values of the **Point** objects are
from one to the number of **Point** objects in the collection. Vertex
index values for the geometry object are from zero to one less than
number of vertices in the geometry. Therefore, the index value of a
vertex is one less than the index value of its corresponding point.
