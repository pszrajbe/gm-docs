# SetProgressBarPosition Method

### Description

The **SetProgressBarPosition** method updates the progress bar. The
position value assigned by the **SetProgressBarPosition** method is
compared to the progress bar range. The progress bar then fills in the
number of blocks that represent the position-value-to-total-range ratio.

### Syntax

object.**SetProgressBarPosition(*position*)**

### Elements

**object**

Required. The **Application** object.

**position**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The position within the progress bar range.

### Remarks

The effect that a value supplied to the **SetProgressBarPosition**
method has on the progress bar depends on its ratio to the assigned
range. The [**SetProgressBarRange**](GM_SetProgressBarRange_Method.htm)
method assigns the progress bar range.

The **SetProgressBarPosition** method must be called after the
[**BeginProgressBar**](GM_BeginProgressBar_Method.htm) method has
enabled the progress bar and after the **SetProgressBarRange** method
has set the progress bar range limits.
