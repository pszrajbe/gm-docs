# BeginProgressBar Method

### Description

The **BeginProgressBar** method enables the progress bar display.

### Syntax

object.**BeginProgressBar**

### Elements

**object**

Required. The **Application** object.

### Remarks

The **BeginProgressBar** method enables the progress bar display;
however, two other methods affect the progress bar after it has been
enabled. The
[**SetProgressBarRange**](GM_SetProgressBarRange_Method.htm) method sets
the upper and lower limits of the progress bar. The
[**SetProgressBarPositionSet**](GM_SetProgressBarPosition_Method.htm)
method updates the progress bar.

The progress bar appears in the third panel of the status bar.
Therefore, for the progress bar to appear, the status bar must be
visible.
