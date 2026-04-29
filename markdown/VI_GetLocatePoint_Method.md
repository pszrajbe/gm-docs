# GetLocatePoint Method

### Description

The **GetLocatePoint** method returns the X, Y, and Z world coordinates
of the locate point. The locate point was the point supplied to the
**SmartLocateService**.**Locate** method in creating the located objects
collection.

### Syntax

object.**GetLocatePoint(*x,*** ***y,** **z*****)**

### Elements

**object**

Required. The **GeometryObject** object.

**x**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *X* world coordinate of the locate point that
located the object.

**y**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Y* world coordinate of the locate point that
located the object.

**z**

***I/O***: Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The *Z* world coordinate of the locate point that
located the object.

### Remarks
