# CreateSubQueueByAttributeFilter Method

### Description

The **CreateSubQueueByAttributeFilter** method creates a subqueue on the
given queue name and attribute filter. The subqueue created is a view of
all queue items that meet the attribute criteria provided in the
attribute filter. This functionality creates the same output subqueue as
the **Create SubQueue** command in the **GMQueuedEdit** control.

### Syntax

object.**CreateSubQueueByAttributeFilter(*SubQueueName, Qname,
AttributeFilter*)**

### Elements

**object**

Required. The **GMQueueOutput** object.

**SubQueueName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description***: The name of the subqueue to be created.

**Qname**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description***: The name of the queue on which the subqueue is to be
created. Must be specified by *ConnectionName.Qname* for static queues.
The dynamic queue name is specified by name only.

**AttributeFilter**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description***: The attribute filter that contains the attribute
criteria.

### Remarks

An error is returned if the attribute filter fails or creates an empty
subqueue.
