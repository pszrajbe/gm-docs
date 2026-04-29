# BeforeQueryRemove Event

### Description

The **BeforeQueryRemove** event is called before a query has been
removed from any underlying queries collection. The event is passed the
query object to be removed, and it returns a value that indicates
whether or not the action should occur.

### Syntax

object\_**BeforeQueryRemove (*objQuery, vbCancel*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQuery**

***I/O***: Input ***R/O***: Required ***DataType***: Query\
***Description***: The query to be removed.  The location in the
QueryFolder hierarchy from which this object will be removed is
available from its Parent and Path properties.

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
