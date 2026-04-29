# QueueDataWindowTag Property

### Description

The **QueueDataWindowTag** property identifies a data window as the
Queued Edit Data window. If a data window is not found with this tag,
the tag is used as the caption for the newly created data window, and
the window\'s propertyset is updated with the new tag.

### Syntax

object.**QueueDataWindowTag**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write String

### Remarks

This property is required. The default value is *QEDDataWidnow*.
