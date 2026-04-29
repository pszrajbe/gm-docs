# SelectKeypoint Method

### Description

The **SelectKeypoint** method selects a specified geometry keypoint.
Typically, this method is used to specify keypoints that are to receive
an action (such as deletion). Optionally, a style object can be applied
to the selected keypoint. The new style can be defined so that a
selected keypoint is easily distinguishable in the Map View.

### Syntax

object.**SelectKeypoint(*Item, keypoint, keyPointStyle*)**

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

**keyPointStyle**

***I/O***: Input ***R/O:*** Optional ***DataType:*** A style object\
***Description:*** A style object to apply to the selected keypoint.

### Remarks
