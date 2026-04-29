# AutoAdvanceWhenStatusChanges Property

### Description

The **AutoAdvanceWhenStatusChanges** property indicates whether or not
to auto advance the queue to the next item when the status is changed on
the current item.

### Syntax

object.**AutoAdvanceWhenStatusChanges**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write Boolean

True - Auto advance to the next item in the queue when the user changes
the **Status** value.

False - Auto advance will not occur when the user changes the **Status**
value. The user will have to select the next item to advance the queue.

### Remarks

This property is required. The default value is False. This property is
controlled from the **Automatically advance when status changes** check
box on the **General** tab on the **Queuing Options** dialog box.
