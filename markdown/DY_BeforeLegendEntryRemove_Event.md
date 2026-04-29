# BeforeLegendEntryRemove Event

### Description

The **BeforeLegendEntryRemove** event is called before a legend entry
has been removed from any underlying legend entries collection. The
event is passed the legend entry object that is removed, and it returns
a value that indicates whether or not the action should occur.

### Syntax

object\_**BeforeLegendEntryRemove (*objLegendEntry, bCancel*)**

### Elements

**object**

Required. The **Legend** object.

**objLegendEntry**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntry\
***Description***:

**bCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *cancel* argument is True, cleanup of the event must occur in the
*Before* event. The corresponding *After* event is not called. In
addition, all subsequent *Before* events are not called. The *Before*
events that were called before the *Before* event that returned a
*cancel* of True have their *After* events called with the *cancel*
arguments set to True.
