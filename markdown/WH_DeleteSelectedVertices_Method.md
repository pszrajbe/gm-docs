# DeleteSelectedVertices Method

### Description

The **DeleteSelectedVertices** method removes all selected vertices from
the geometry. This method requires that one or more vertices be
selected. Vertices can be selected by either the **SelectKeypoint**
method or by the **SelectAllKeypoints** method.

### Syntax

object.**DeleteSelectedVertices(*Item*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:***\
***Description***: A specific geometry object in the
**GeometryEditService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

### Remarks

The **DeleteSelectedVertices** method fails if an invalid geometry would
result from the deletion. Therefore, the **IsEditable** method is
recommended as a means of testing whether a deletion is valid before
calling **DeleteSelectedVertices** method.
