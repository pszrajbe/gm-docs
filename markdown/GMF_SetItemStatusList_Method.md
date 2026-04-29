# SetItemStatusList Method

### Description

The **SetItemStatusList** method is used to define the valid statuses
for a queue. This method can be called multiple times for different
statuses.

### Syntax

object.**SetItemStatusList(*Qname, StatusName, value*)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**Qname**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The name of the queue. The queue must exist before this
method is called. Use the **GMQueueOutput** control to create the queue.

**StatusName**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The status name displayed in the \"Status
Review/Update\" drop-down list.

**Value**

***I/O***: Input ***R/O***: Required ***DataType***: Long***\
Description***: An associated value that is used to update the status
field upon user selection.

### Return Value

The following error is returned if the method fails:

GM_QED_NoQueueFoundForQueue - 0x9C43 -\"No queue found for queue name\"

### Remarks

The status is limited to long values and defaults are not provided.
