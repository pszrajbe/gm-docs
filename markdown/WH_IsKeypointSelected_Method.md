# IsKeypointSelected Method

### Description

The **IsKeypointSelected** method determines whether a specified
geometry keypoint is selected. If the specified keypoint is selected,
this method returns a **True** value. Otherwise, this method returns a
**False** value.

### Syntax

object.**IsKeypointSelected(*Item, keypoint*)**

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

### Return Value

***DataType:*** Boolean\
***Description:*** Returns a **True** value if the specified keypoint is
selected. Otherwise, this method returns a **False** value.

### Remarks
