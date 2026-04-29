# Overwrite Property

### Description

The **Overwrite** property specifies that an existing queue can be
overwritten.

### Syntax

object.**Overwrite**

### Elements

**object**

Required. The **GMQueueOutput** object.

### DataType

Read-Write Boolean

### Remarks

This property is optional, and the default value is False.

When the **Queue Name** field loses focus on the **GMQueueOutput**
control, the following occurs:

- If **Overwrite** is False and the queue name is not unique or blank,
  the following message displays: *Names must be unique and cannot be
  blank. Please key in another name.*
- If **Overwrite** is True and the queue is found in the query folders,
  the queue that was found is deleted and replaced with the new queue.
  If the queue name is blank, the following message displays: *Names
  cannot be blank. Please key in a name.*
