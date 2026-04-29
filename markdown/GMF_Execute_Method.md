# Execute Method

### Description

The **Execute** method creates the queue.

### Syntax

object.**Execute**

### Elements

**object**

Required. The **GMQueueOutput** object.

### Return Value

None

### Remarks

This method raises the following errors if the queue cannot be created:

- GM_Q_AppPropNotDefined - Application property not defined.
- GM_Q_QueueNamePropNotDefined -- QueueName property not defined.
- GM_Q_ConnectionNamePropNotDefined -- ConnectionName Property not
  defined.
- GM_QED_NoRecordSetForQueue -- No record for queue.
- GM_QED_InvalidStatusFieldNam -- Status field name is invalid for
  record set queue.
- GM_QED_InvalidStatusType -- Invalid status field type. The field type
  must be a numeric.
