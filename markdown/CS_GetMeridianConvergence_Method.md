# GetMeridianConvergence Method

### Description

The **GetMeridianConvergence** method returns the meridian convergence
of the projection reference space at a specified geographic point. This
meridian convergence is the angle from the positive Y projection space
axis to geographic North.

### Syntax

object.**GetMeridianConvergence(*Longitude, Latitude, Height,
MeridianConvergence*)**

### Elements

**object**

Required. The **RefSpaceMgr** object.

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

**MeridianConvergence**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\
***Description:*** The meridian convergence angle (in radians)

### Remarks
