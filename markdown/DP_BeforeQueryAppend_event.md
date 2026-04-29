# BeforeQueryAppend Event

### Description

The **BeforeQueryAppend** event is called before a query has been
appended to any underlying queries collection. The event is passed the
query object to be appended, and it returns a value that indicates
whether or not the action should occur.

### Syntax

object\_**BeforeQueryAppend (*objQuery, vbCancel*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQuery**

***I/O***: Input ***R/O***: Required ***DataType***: Query\
***Description***: The query to be appended.  The location in the
QueryFolder hierarchy at which this object will be appended is available
from its Parent and Path properties.

**vbCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Value that indicates whether or not the action should
occur.

### Remarks

If the *cancel* argument is True, cleanup of the event must occur in the
*Before* event. The corresponding *After* event is not called. In
addition, all subsequent *Before* events are not called. The *Before*
events that were called before the *Before* event that returned a
*cancel* of True have their *After* events called with the *canceled*
arguments set to True.
