# ActiveItem Property

### Description

The **ActiveItem** property specifies the current item number in the
active queue that is displayed in the Queued Edit windows.

### Syntax

object.**ActiveItem**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write Long

### Remarks

Required. The default value when a queue is first made active is 1. If
the queue has been traversed, the last item displayed will be the item
number. This is also displayed on the Queued Edit control in the
**Current Item** field.
