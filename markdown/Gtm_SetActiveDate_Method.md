# SetActiveDate Method

### Description

The **SetActiveDate** method sets the active temporal date. The method
allows users to view historical data.

### Syntax

object.**SetActiveDate(*Date*)**

### Elements

**object**

Required. The **Transaction** object.

**Date**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The date to set as the active temporal date. This
optional parameter must contain a variable of type DATE.

### Remarks

The **SetActiveRevisionSet** and **SetActiveDate** method calls produce
mutually exclusive states in a GTM session. Calling either will clear
the value set by the other call. In order to return to the previous
state, the previous call must be re-invoked.

The active date defines the data that is exposed through the feature
view. If an active date is set, the data is temporally filtered based on
the date. If there is no active date, the data coming through the view
is what is currently active.

Calling the **SetActiveDate** method with no *Date* parameter results in
no active date being defined.
