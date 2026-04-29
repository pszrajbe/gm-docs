# AfterQueryChange Event

### Description

The **AfterQueryChange** event is called after a query has been changed.
The event is passed the query object that was changed, the type of
change, and the status of whether or not the change occurred.

### Syntax

object\_**AfterQueryChange (*objQuery, shChangeType, vbCanceled*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQuery**

***I/O***: Input ***R/O***: Required ***DataType***: Query\
***Description***: The query that was changed.

**shChangeType**

***I/O***: Input ***R/O***: Required ***DataType***: Integer\
***Description***: The change type: 1 - Name, 2 - Description

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Value that indicates whether the change occurred or
not

### Remarks

If the *Before* event was called, and it returned a *cancel* value of
True, the corresponding *After* event is not called. If the *Before*
event returned a *cancel* value of False, the corresponding *After*
event is called. If the change to the query fails, all *After* events
are called with a *canceled* value of True.
