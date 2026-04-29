# SetActiveDate Procedure

### Description

The **SetActiveDate** procedure is used to set the active date setting.

### Syntax

**GTM.SetActiveDate(*ActiveDate*)**

### Elements

**ActiveDate**

***I/O***: Input ***R/O***: Optional ***DataType***: DATE\
***Description***: The date to set as the active temporal date.

### Remarks

The active date defines the data that is exposed through the feature
view. If an active date is set, the data is temporally filtered based on
the date. If there is no active date, the data coming through the view
is what is currently active.

Calling the **SetActiveDate** procedure with no date parameter results
in no active date\'s being defined.
