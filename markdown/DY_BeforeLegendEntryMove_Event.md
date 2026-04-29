# BeforeLegendEntryMove Event

### Description

The **BeforeLegendEntryMove** event is called before a legend entry has
been moved in any underlying legend entries collection. The event is
passed the legend entry object to be moved, the legend entries
collection to which it is moved, and the location in the collection to
which it is moved; and it returns a value that indicates whether or not
the action should occur.

### Syntax

object\_**BeforeLegendEntryMove (*objLegendEntry, objLegendEntries,
lIndex, bCancel*)**

### Elements

**object**

Required. The **Legend** object.

**objLegendEntry**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntry\
***Description***:

**objLegendEntries**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntries\
***Description***:

**lIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***:

**bCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *cancel* argument is true, cleanup of the event must occur in the
*Before* event. The corresponding *After* event is not called. In
addition, all subsequent *Before* events are not called. The *Before*
events that were called before the *Before* event that returned a
*cancel* of True have their *After* events called with the *cancel*
arguments set to True.
