# CreateSubQueueBySpatialFilter Method

### Description

The **CreateSubQueueBySpatialFilter** method creates a subqueue on the
given queue name and SpatialFilterGeometry blob. The subqueue created is
a view of all queue items that overlap the provided
SpatialFilterGeometry blob (using the *gdbTouches* spatial operator).
This functionality creates the same output subqueue as the **Create
SubQueue** command in the **GMQueuedEdit** control.

### Syntax

object.**CreateSubQueueBySpatialFilter(*SubQueueName, Qname,
SpatialFilterGeometry*)**

### Elements

**object**

Required. The **GMQueueOutput** object.

**SubQueueName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description***: The name of the subqueue to be created.

**Qname**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description***: The name of the queue on which the subqueue is to be
created. Must be specified in the format of *ConnectionName.Qname* for
static queues. The dynamic queue name is specified by name only.

**SpatialFilterGeometry**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description***: The SpatialFilterGeometry blob which the queue items
overlap.

### Remarks

An error is returned if the spatial filter fails or creates an empty
subqueue.
