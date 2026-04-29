# RollbackConflictResolution Method

### Description

The **RollbackConflictResolution** method discards all of the selections
that were made by calls to the **ResolveConflicts** method, which
reverts the features back to being in conflict.

### Syntax

object.**RollbackConflictResolution(*RevisionSetName*)**

### Elements

**object**

Required. The **Transaction** object.

**RevisionSetName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of the revision set.

### Remarks

This method discards the selections made by the calls to
**ResolveConflicts**, and places the revision set back in a state where
it can be used.
