# GetFaceID Method

### Description

The **GetFaceID** method returns the ID of a face associated with this
feature, given its index on this feature.

### Syntax

object.**GetFaceID(*index*)**

### Elements

**object**

Required. The **TopoFeature** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: A sequential face index for the feature, falling
between 1 and **TopoFeature.FaceCount**.

### Return Value

***DataType***: long\
***Description:*** The ID of the specified face within the
**TopoSystem**.

### Remarks
