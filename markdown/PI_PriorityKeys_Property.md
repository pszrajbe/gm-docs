# PriorityKeys Property

### Description

The **PriorityKeys** property defines priority keys that are used to
find the geometry with the highest and lowest priority in conflict that
will be declared as non-conflict geometry.

### Syntax

object.**PriorityKeys**

### Elements

**object**

Required. The **ConflictDetectionPipe** object.

### DataType

Read-only SortKeys

### Remarks

The property is readonly, but the collection is read-write.

The key with SortAscendingFlag set to TRUE will find the geometry with
the lowest priority, and the key with SortAscendingFlag set to FALSE
will find the geometry with the highest priority.

If the collection is empty (no priority key), all geometries in conflict
will be declared as conflict.
