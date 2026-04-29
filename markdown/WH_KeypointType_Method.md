# KeypointType Method

### Description

The **KeypointType** method returns a value indicating whether the
specified keypoint is an end keypoint. This method requires the requires
two inputs. The first input specifies the geometry object receiving
whose keypoint is to be tested. The second input is the index of the
keypoint to test.

### Syntax

object.**KeypointType(*Item, keypoint*)**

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

***DataType:*** Long\
***Description:*** The type of keypoint. A return value of 1 indicates
that the keypoint is not an end keypoint. A return value of 2 indicates
that the keypoint is an end keypoint.

### Remarks
