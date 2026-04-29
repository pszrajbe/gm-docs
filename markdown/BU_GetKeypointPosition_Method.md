# GetKeypointPosition Method

### Description

The **GetKeypointPosition** method returns the position (as a **Point**
object) of a specific keypoint defined by the given geometry.

### Syntax

module.**GetKeypointPosition(*geometry, index*)**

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

***DataType***: **Point** object

### Remarks
