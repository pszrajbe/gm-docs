# QueueName Property

### Description

The **QueueName** property specifies the name of the queue to create.

### Syntax

object.**QueueName**

### Elements

object

Required. The **GMQueueOutput** object.

### DataType

Read-Write String

### Remarks

Required. If the **Overwrite** property is True, the specified
**QueueName** does not have to be unique. If the **Overwrite** property
is False, the specified **QueueName** must be unique. If the
**QueueName** is not unique, an error is raised:

GM_Q_NotAUniqueQueueName -- "Queue name must be unique."

If the queue is a static queue, the connection name must be specified to
create the static queue.
