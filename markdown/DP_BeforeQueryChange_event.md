# BeforeQueryChange Event

### Description

The **BeforeQueryChange** event is called before a query has been
changed. The event is passed the query object that will be changed and
the type of change and the new value, and it returns a value that
indicates whether or not the action should occur.

### Syntax

object\_**BeforeQueryChange (*objQuery, shChangeType, vNewValue,
vbCancel*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQuery**

***I/O***: Input ***R/O***: Required ***DataType***: Query\
***Description***: The query that will be changed.

**shChangeType**

***I/O***: Input ***R/O***: Required ***DataType***: Integer\
***Description***: The change type: 1 - Name, 2 - Description

**vNewValue**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The new value of the change type for the query.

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

The possible set of values available for the sh*ChangeType* parameter
indicate the following:

[·]{style="font-family:Symbol"}  gmqfctName: 1 - The name of the query
changing/changed.

[·]{style="font-family:Symbol"}  gmqfctDescription: 2 - The description
of the query changing/changed.
