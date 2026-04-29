# QueueType Property

### Description

The **QueueType** property specifies whether the queue is a static queue
or a dynamic queue. If the **QueueType** is dynamic, the
**GMQueueOutput** control displays only a queue name field. If the
**QueueType** is static, the **GMQueueOutput** control displays a combo
box that contains a list of read-write connections and a queue name
field.

### Syntax

object.**Queuetype**

### Elements

**object**

Required. The **GMQueueOutput** object.

### DataType

Read-Write enum type

### Remarks

This property is optional. The default value is *gmqeDynamicQueue*.

Possible values are:

- *gmqeDynamicQueue* -- dynamic queue
- *gmqeStaticQueue* -- static queue
