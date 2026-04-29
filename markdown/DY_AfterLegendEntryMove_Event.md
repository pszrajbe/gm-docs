# AfterLegendEntryMove Event

### Description

The **AfterLegendEntryMove** event is called after a legend entry has
been moved in any underlying legend entries collection. The event is
passed the legend entry object that was moved, the legend entries
collection from which it was moved, the location in the previous
collection from which it was moved, and the status of whether or not the
Move occurred.

### Syntax

object\_**AfterLegendEntryMove(*objLegendEntry, objLegendEntries,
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

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *Before* event was called, and it returned a *cancel* value of
True, the corresponding *After* event is not called. If the *Before*
event returned a *cancel* value of False, the corresponding *After*
event is called. If the **Move** method of a legend entries collection
fails, all *After* events are called with a *cancel* value of True.
