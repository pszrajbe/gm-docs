# StatusList Property

### Description

The **StatusList** property specifies a valid list of statuses for the
queue. A variant array string is used to define multiple status pairs.
These statuses are presented to the Queued Edit user in the **Status**
drop-down list. They are used by the Queued Edit user to update the
defined **Status** field.

### Syntax

object.**StatusList**

### Elements

**object**

Required. The **GMQueueOutput** object.

### DataType

Read-Write Variant

### Remarks

This property is optional. The format to define multiple status list
value pairs is the *value = \"status string\"*. An example of a
StatusList array is 1=\"Accept\",2=\"Unedited\",3=\"Delete\". If not
specified, the **GMQueuedEdit** control does not allow status updates
for this queue.
