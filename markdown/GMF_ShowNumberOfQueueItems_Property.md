# ShowNumberOfQueueItems Property

### Description

The **ShowNumberOfQueueItems** property indicates whether or not to
display the number of items per queue or subqueue in the list of queue
names.

### Syntax

object.**ShowNumberOfQueueItems**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write Boolean

True - The number of items is displayed by each queue or subqueue name
in the **Feature Classes, Queries, and Queues** combo box.

False - The number of items is not displayed by each queue or subqueue
name in the **Feature Classes, Queries, and Queues** combo box.

### Remarks

This property is required. The default Value is False. This property is
controlled from the **Show number of items in a queue** check box on the
**General** tab of the **Queuing Options** dialog box.
