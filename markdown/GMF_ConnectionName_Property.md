# ConnectionName Property

### Description

The **ConnectionName** property specifies the name of the connection
that the user has selected from the **ConnectionName** combo box. This
property is only valid for static queues.

### Syntax

object.**ConnectionName**

### Elements

object

Required. The **GMQueueOutput** object.

### DataType

Read-Write String

### Remarks

The property is populated only if the **QueueType** property is
*gmqeStaticQueue*.
