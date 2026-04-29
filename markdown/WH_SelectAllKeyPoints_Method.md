# SelectAllKeyPoints Method

### Description

The **SelectAllKeyPoints** method selects all geometry keypoints.
Optionally, a style object can be applied to the keypoints. The new
style can be defined so that selected keypoints are easily
distinguishable in the Map View.

### Syntax

object.**SelectAllKeyPoints(*Item, keyPointStyle*)**

### Elements

**object**

Required. The **GeometryEditService** object.

**Item**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** A specific geometry object in the
**GeometryEditService** object. The item can be designated by the
variable used for the geometry object when it was appended to the
collection or by its index within the collection.

**keyPointStyle**

***I/O***: Input ***R/O:*** Optional ***DataType:*** A style object\
***Description:*** A style object to apply to the selected keypoint.

### Remarks
