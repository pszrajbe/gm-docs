# SetKeypointStyle Method

### Description

The **SetKeypointStyle** method applies a style object to all geometry
keypoints of a specified type. The type can be end points or non-end
points of the geometry.

### Syntax

object.**SetKeypointStyle(*Item* *keypointType*, *Style*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** A specific geometry object in the
**GeometryEditService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

**keypointType**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The type of keypoint that is to be rendered with the
specified style.

**Style**

***I/O***: Input ***R/O:*** Required ***DataType:*** A style object\
***Description:*** The style object to apply.

### Remarks
