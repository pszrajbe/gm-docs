# SetItemStatusFieldName Method

### Description

The **SetItemStatusFieldName** method is used to define the status field
in the queue recordset.

### Syntax

object.**SetItemStatusFieldName(*Qname, StatusFieldName*)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**Qname**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The name of the queue. The queue must exist before this
method is called. Use the **GMQueueOutput** control to create the queue.

**StatusFieldName**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The field name in the recordset to be updated when the
user selects one of the defined statuses.

### Return Value

The following errors may be returned if the method fails:

GM_QED_NoQueueFoundForQueue - 0x9C43 -\"No queue found for queue name\"

GM_QED_InvalidStatusFieldName - 0x9C51 - \"Status field name is invalid
for queue\"

### Remarks

If this is not set, the item status is not displayed on the Queued Edit
control for the user to modify.
