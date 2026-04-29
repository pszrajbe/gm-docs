# StartQueuedEditControl Method

### Description

The **StartQueuedEditControl** method starts the **GMQueuedEdit**
dockable control and makes it visible.

### Syntax

Object. **StartQueuedEditControl(*ActiveQueueName*)**

### Elements

**object**

Required. The **GMQueueOutput** object.

**ActiveQueueName**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** String***\
Description***: The queue to make active when the dockable control is
created. Needs to be specified in the format of
*ConnectionName.ActiveQueueName* for static queues. The dynamic queue
name is specified by name only.

### Return Value

None

### Remarks

The possible states for the **GMQueuedEdit** dockable control and what
occurs when **StartQeuedEdit** is invoked, are as follows:

- **GMQueuedEdit dockable control does not exist and the
  StartQueuedEditControl method is called with the ActiveQueueName
  defined:** The **GMQueuedEdit** dockable control is created and the
  active queue is set to the specified queue defined in the
  *ActiveQueueName* parameter.
- **GMQueuedEdit dockable control does not exist and the
  StartQueuedEditControl method is called without the ActiveQueueName
  defined:** The **GMQueuedEdit** dockable control is created without an
  active queue.
- **GMQueuedEdit dockable control is active and the
  StartQueuedEditControl method is called with the ActiveQueueName
  defined:** The **GMQueuedEdit** dockable control is made visible (if
  not visible) and the active queue is set to the specified queue
  defined in the *ActiveQueueName* parameter.
- **GMQueuedEdit dockable control is active and the
  StartQueuedEditControl method is called without an ActiveQueueName
  defined:** The **GMQueuedEdit** dockable control is made visible (if
  not visible) without an active queue.
