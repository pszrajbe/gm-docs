# SetProgressBarRange Method

### Description

The **SetProgressBarRange** method establishes the upper and lower
limits of the progress bar range. The
[**SetProgressBarPosition**](GM_SetProgressBarPosition_Method.htm)
method uses this range to determine how to update the progress bar.

### Syntax

object.**SetProgressBarRange(*lower, upper*)**

### Elements

**object**

Required. The **Application** object.

**lower**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The lower limit of the progress bar range.

**upper**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The upper limit of the progress bar range.

### Remarks

The **SetProgressBarRange** method must be set after the
**BeginProgressBar** method has been called. Otherwise, its limits are
ignored. The highest possible range is 2147483647.
