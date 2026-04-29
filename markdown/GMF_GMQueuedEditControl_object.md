# GMQueuedEditControl Object

### Description

The **GMQueuedEditControl** object is a viewing tool that lets you
review a queue, query, feature class, category, or reference feature. A
*queue* is a recordset that consists of a list of items that are
displayed to the user one record at a time in the
**GMQueuedEditControl**. An *item* is a single entry in the queue.
Additional information about the item can be defined, but this is not
required for the item to be traversed in the **GMQueuedEditControl**.

The **GMQueuedEditControl** contains the required user interface for
queue operations such as queue (or feature class, query, or category)
selection, queue navigation, and specific view options. It also provides
the user interface required for additional queued edit operations such
as marking the status of an item and presenting an editable related item
message. The **GMQueuedEditControl** supports any GeoMedia-compatible
container.

Queues are created through a Queued Edit client using the
**GMQueuedOutput** control. You can also select a feature class or query
for review. Queues, feature classes, and queries honor the active
spatial filter during the queue review.

The **GMQueuedEditControl** object provides an API for the following
queued edit capabilities:

- Queue navigation
- View options
- Zoom Options
- List of queues for navigation
- Mark the status of a queue item
- Optional user-definable symbology for queue item through the legend
- Locator box around the queue item
- Queue map and data window
- Create subqueue
- Delete queue
- Sort queue
- Queue statistics
- Generate queue statistics report

### Remarks

Queued Edit supports two types of queues: dynamic and static. You can
also define subqueues, which are user-defined views into a specific
queue. Both types of queues, and subqueues are persisted in the
GeoWorkspace in the query subfolders.

#### Dynamic Queues

A dynamic queue is a recordset that remains active in the notification
system. As changes are made to the original data, the queue recordset
reflects those changes. Likewise, changes made to the queue are directly
reflected in the original data. A record or item in the dynamic queue is
not preserved or maintained if it no longer meets the criteria that
qualified it for the queue. For example, the number of items in a
validation queue decreases as the anomalies are reviewed and corrected.
If a new qualifying anomaly is created, a new item appears in the queue.

If the recordset is closed, for example because the properties on a
validation pipe are modified, the queue is closed and the user must
reselect the queue from the queue list to reactivate it.

The status and description of dynamic queue items are not persisted by
**GMQueuedEditControl**. If the fields are defined on the recordset as
writeable, **GMQueuedEditControl** can update any modified status and
description fields that are defined in the queue. The responsibility of
creating these fields is the host application\'s.

#### Static Queues

A static queue is a recordset that resides in a database and has been
severed from the original data in the database. Changes to the original
data are not reflected in the queue, nor are changes made to the queue
reflected in the original data. Each record or item of the queue is
maintained independently. For example, the number of items in a
validation static queue does not decrease as the anomalies are corrected
in the original data. Instead, the static queue remains a record or
snapshot of the problems found.

#### Subqueues

Subqueues are user-defined views into a specific queue. Subqueues are
based on an attribute query filter or a spatial filter. The subqueue is
always a subset of the queue. Subqueues of subqueues are not permitted.
The items in the subqueue are not removed from the parent queue. A
change of status in the item is reflected in both the queue and
subqueue. Subqueues can be defined for either dynamic or static queues.

See [**Queue Storage**](GMF_Queue_storage.htm) for details on how queues
are stored in query folders.
