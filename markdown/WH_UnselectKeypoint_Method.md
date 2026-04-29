# UnselectKeypoint Method

### Description

The **UnselectKeypoint** method deselects a specified geometry keypoint.
The keypoint is specified by its index within the geometry.

### Syntax

object.**UnselectKeypoint(*Item, keypoint*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** A specific geometry object in the
**GeometryEditService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

**keypoint**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The index of the keypoint within the geometry.

### Remarks
