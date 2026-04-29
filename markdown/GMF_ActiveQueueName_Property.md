# ActiveQueueName Property

### Description

The **ActiveQueueName** property specifies the queue name that currently
defines the active queue for navigation, and makes that queue the active
queue.

### Syntax

object.**ActiveQueueName**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write String

### Remarks

This property is optional, but is required before any queue navigation
can occur. The default value is an empty string which indicates no
active queue. If a specified queue name is not a valid queue, an error
message is returned. When a NULL queue name is defined, the active queue
is closed, and the **GMQueuedEditControl** is reset to its initial
creation state with no active queue.

A queue, query, feature class, or category is made the active queue on
the **GMQueuedEditControl** by using this property. The queue is made
the active queue in the **GMQueuedEditControl** by setting the
**ActiveQueueName** property to the queue name string. To make a query,
feature class, or category the active queue in the
**GMQueuedEditControl**, the **ActiveQueueName** is set to the full path
string, separated by tabs, to the respective query, feature class, or
category location in the query folders. For example, to set the active
queue to a feature class, the following might be used:

GMQueuedEditControl.ActiveQueueName = \"Features\" & vbtab &
\"USSampleDataSet\" & vbtab & \"Counties\"
