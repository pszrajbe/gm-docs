# AfterQueryRemove Event

### Description

The **AfterQueryRemove** event is called after a query has been removed
from any underlying queries collection. The event is passed the query
object that was removed, and the status of whether the Remove occurred
or not.

### Syntax

object\_**AfterQueryRemove (*objQuery, vbCanceled*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQuery**

***I/O***: Input ***R/O***: Required ***DataType***: Query\
***Description***: The query that was removed.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Value that indicates whether the remove occurred or
not.

### Remarks

If the *Before* event was called, and it returned a *cancel* value of
True, the corresponding *After* event is not called. If the *Before*
event returned a *cancel* value of False, the corresponding *After*
event is called. If the **Remove** method of queries collection fails,
all *After* events are called with a *canceled* value of True.
