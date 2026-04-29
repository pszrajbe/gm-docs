# StatusChange Event

### Description

The **StatusChange** event is fired when a status is selected on the
status pulldown. The event contains the status value.

### Syntax

object\_**StatusChange(statusvalue, vBookmark, Recordset, Qname)**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

**statusvalue**

***I/O***: Input ***R/O***: Required ***DataType***: int***\
Description***: The value associated with the status string. See the
\"SetItemStatusList\" property for more information.

**vBookmark**

***I/O***: Input ***R/O***: Required ***DataType***: Variant***\
Description***: The bookmark of the record in the recordset that is
being changed.

**Recordset**

**I/O**: Input ***R/O***: Required ***DataType***: **GRecordset*\
Description***: The queue recordset.

**Qname**

***I/O***: Input ***R/O***: Required ***DataType***: String***\
Description***: The name of the queue.

### Remarks
