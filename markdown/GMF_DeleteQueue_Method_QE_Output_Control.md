# DeleteQueue Method

### Description

This method deletes the specified queue.

### Syntax

**DeleteQueue(*Qname*)**

### Elements

**object**

Required. The **GMQueueOutput** object.

**Qname**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String***\
Description***: The name of the queue to be deleted. Must be specified
in the format of *ConnectionName.Qname* for static queues. The dynamic
queue name is specified by name only.

### Return Value

None

### Remarks

The deletion of a dynamic queue deletes the queue from the query
folders. Deletion of a static queue deletes the queue from the query
folders as well as from the connection.
