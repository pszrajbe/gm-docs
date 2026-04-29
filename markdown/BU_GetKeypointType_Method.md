# GetKeypointType Method

### Description

The **GetKeypointType** method returns the keypoint type (such as
*gmssOnEndPoint*) of a specific keypoint defined by the given geometry
object.

### Syntax

module.**GetKeypointType(*geometry, index*)**

### Elements

**module**

The **GeometryInfo** module.

**geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry object\
***Description***: The geometry object for which to get the keypoint
type.

**index**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description***: The index of the keypoint. A valid range is from 1 to
the number of keypoints.

### Return Value

***DataType***: Long

### Remarks
