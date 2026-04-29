# DeleteQueue Method

### Description

This method is used to delete a queue. If the queue being deleted is a
static queue, the queue name must be in the format of
"connectionname.queuename". The dynamic queue name is specified by name
only.

### Syntax

object.**DeleteQueue(*Qname*)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**Qname**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The name of the queue to delete.

### Return Value

The following error may be returned if the method fails:

GM_QED_NoQueueFoundForQueue - 0x9C43 -\"No queue found for queue name\"

### Remarks

If the queue being deleted is also active in the Queued Edit control the
queue must be closed before deleting to release the queue record. To
close the queue, set the **GMQueuedEditControl.ActiveQueueName**.
