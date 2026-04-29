# SetItemDscFieldName Method

### Description

The **SetItemDscFieldName** method is used to define the field in the
queue recordset as the item description field. If this is defined, the
designated description field is displayed to the Queued Edit user as the
item description in the Description Box on the Queued Edit control.

### Syntax

object.**SetItemDscFieldName(*Qname, DscFieldName*)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**Qname**

***I/O***: Input ***R/O***: Required ***DataType***: string***\
Description***: The name of the queue. The queue must exist before this
method is called. Use the **GMQueueOutput** control to create the queue.

**DscFieldName**

***I/O***: Input ***R/O***: Required ***DataType***: string***\
Description***: The field name in the recordset that contains the text
to display for each record.

### Return Value

The following errors may be returned if the method fails:

GM_QED_NoQueueFoundForQueue - 0x9C43 -\"No queue found for queue name\"

GM_QED_InvalidDSCFieldName - 0x0C52 - \"Description field name is
invalid for the queue\"

### Remarks

If this is not set, the item description is not displayed.
