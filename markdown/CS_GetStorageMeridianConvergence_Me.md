# GetStorageMeridianConvergence Method

### Description

The **GetStorageMeridianConvergence** method returns the meridian
convergence of the storage reference space at a specified geographic
point. This meridian convergence is the angle from the positive Y
storage space axis to geographic North.

### Syntax

object.**GetStorageMeridianConvergence(*Longitude, Latitude, Height,
StorageMeridianConvergence*)**

### Elements

**object**

Required. The **CoordSystem** object.

**Longitude**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The longitude of the specified point (in radians)

**Latitude**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The latitude of the specified point (in radians)

**Height**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The height of the specified point (in meters). In an
application limited to 2-D this value may be set to zero.

**StorageMeridianConvergence**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The storage meridian convergence angle (in radians)

### Remarks
