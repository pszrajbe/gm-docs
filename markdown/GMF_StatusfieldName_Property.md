# StatusFieldName Property

### Description

The **StatusFieldName** property specifies a field name in the
**GRecordset** (as defined in the **InputRecordset** property) to be
updated when the user selects one of the defined statuses. The
**GRecordset** must be read-write for the specified field to be updated.
The specified field type must be numeric.

### Syntax

object.**StatusFieldName**

### Elements

**object**

Required. The **GMQueueOutput** object.

### DataType

Read-Write String

### Remarks

Optional. If not specified, the **GMQueuedEdit** control does not allow
status updates for this queue. A Status List must be provided for the
Queued Edit user to modify the status through the Queued Edit control.
