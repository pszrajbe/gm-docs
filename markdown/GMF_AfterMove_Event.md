# AfterMove Event

### Description

The **AfterMove** event is fired when **MoveFirst**, **MovePrevious**,
**MoveNext**, or **MoveLast** buttons are clicked, or when the ENTER key
is pressed on Current Item control. This event is fired after the
corresponding **QueuedEdit** control action is completed. It is useful
for post-processing the queue recordset.

### Syntax

object\_**AfterMove(NavigationMode, CurrentItemNumber, vCurrentBookmark,
Recordset, Qname)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**NavigationMode**

***I/O***: Input ***R/O***: Required ***DataType***:
*eQueueNavigationModes****\
Description***: The move event that the user used to navigate the queue.
See the **Remarks** for a list of options.

**CurrentItemNumber**

***I/O***: Input ***R/O***: Required ***DataType***: Long***\
Description***: The current item number in the queue after the move, as
seen on the Queued Edit control.

**vCurrentBookmark**

***I/O***: Input ***R/O***: Required ***DataType***: Variant***\
Description***: The bookmark of the new queued item.

**Recordset**

***I/O***: Input ***R/O***: Required ***DataType***: **GRecordset*\
Description***: The queue recordset on which the move was issued.

**QName**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The name of the queue on which the move was issued.

### Remarks

The *NavigationMode* parameter can be set to one of the following
*eQueueNavigationModes*:

*gmQEdtMoveFirst\
gmQEdtMovePrevious\
gmQEdtGoTo\
gmQEdtMoveNext*
