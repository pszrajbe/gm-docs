# GetRange Method

### Description

The **GetRange** method returns the geometric range of a given geometry
object.

### Syntax

module.**GetRange(*geometry, loRange, hiRange*)**

### Elements

**module**

The **GeometryInfo** module.

**geometry**

***I/O***: Input ***R/O:*** Required ***DataType:*** Geometry object\
***Description***: The geometry for which to get the range.

**loRange**

***I/O***: Output ***R/O:*** Required ***DataType:*** Point object\
***Description***: A **Point** object representing the minimum
coordinates of the geometry.

**hiRange**

***I/O***: Output ***R/O:*** Required ***DataType:*** Point object\
***Description***: A **Point** object representing the maximum
coordinates of the geometry.

### Remarks
