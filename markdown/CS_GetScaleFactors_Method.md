# GetScaleFactors Method

### Description

The **GetScaleFactors** method returns the scale factors of the
projection reference space at a specified geographic point. These scale
factors reflect the distortion along the projected parallel (k), along
the projected meridian (h), and in the projected area(s).

### Syntax

object.**GetScaleFactors(*Longitude, Latitude, Height, K, H, S*)**

### Elements

**object**

Required. The **RefSpaceMgr** object.

**Longitude**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The longitude, specified in radians.

**Latitude**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The latitude, specified in radians.

**Height**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The height, specified in meters.

**K**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\*\
***Description:*** The returned scale factor, which is unitless, that
reflects the distortion along the projected parallel (k).

**H**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\*\
***Description:*** The returned scale factor, which is unitless, that
reflects the distortion along the projected meridian (h).

**S**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Double\*\
***Description:*** The returned scale factor, which is unitless, that
reflects the distortion in the projected area.

### Remarks
